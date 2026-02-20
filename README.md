# contract10.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract Contract10 {
    event Updated(uint newValue);

    function update(uint x) public {
        emit Updated(x);
    }
}
