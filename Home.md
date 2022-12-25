12/25 todo

https://github.com/beom-ki/decipher-poc/blob/5b7080a16fd9de58b98aac638097c00d754c3efa/contracts/Dutch_Auction.sol#L32-L33 <br>
현재는 epoch 가 계속 쓰일 줄 알고, epoch 가 첫 키로 항상 쓰이게 만들었는데, 이 부분은 그냥 현재 에포크만 쓰인다고 생각해서 없애버려도 되겠다.
bid 할 때 auction valid 한지 먼저 체크. <br>
가격 같아도 array 로 하니까 선입선출 가능할 것 같다.