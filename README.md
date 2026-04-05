# Insurance-Pool
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

import "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

contract BaseInsurancePool is Ownable {
    IERC20 public stablecoin;
    uint256 public totalPool;
    mapping(address => uint256) public coverage;

    event Insured(address user, uint256 amount);
    event ClaimPaid(address user, uint256 amount);

    constructor(address _stablecoin) {
        stablecoin = IERC20(_stablecoin);
    }

    function buyCoverage(uint256 amount) external {
        stablecoin.transferFrom(msg.sender, address(this), amount);
        coverage[msg.sender] += amount * 5; // 5x coverage
        totalPool += amount;
        emit Insured(msg.sender, amount);
    }

    function claim(uint256 amount) external {
        require(coverage[msg.sender] >= amount, "Insufficient coverage");
        coverage[msg.sender] -= amount;
        stablecoin.transfer(msg.sender, amount);
        emit ClaimPaid(msg.sender, amount);
    }
}
