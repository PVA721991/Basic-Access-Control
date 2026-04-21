# Basic-Access-Control
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract AccessControl {
    mapping(address => bool) public admins;
    mapping(address => bool) public users;

    constructor() {
        admins[msg.sender] = true;
    }

    modifier onlyAdmin() {
        require(admins[msg.sender], "Not admin");
        _;
    }

    function addUser(address user) public onlyAdmin {
        users[user] = true;
    }

    function removeUser(address user) public onlyAdmin {
        users[user] = false;
    }

    function isUser(address user) public view returns (bool) {
        return users[user];
    }
}
