---
title: "String Transactions"
date: 2019-10-15 13:00:00 -0000
categories: Spring
tags: Spring, Transactions
---

## Spring, Transactions

#### Q1. Transaction 성질에 대하여 설명해보시오. (ACID)

<details><summary style="font-size:15px">보기</summary>
  
---

#### 1. 원자성(Atomicity)
한 트랜잭션 내에서 실행한 작업들은 하나로 간주한다. 즉, 모두 성공 또는 모두 실패. 

#### 2. 일관성(Consistency)
트랜잭션은 일관성 있는 데이타베이스 상태를 유지한다. (data integrity 만족 등.)


#### 3. 격리성(Isolation)
동시에 실행되는 트랜잭션들이 서로 영향을 미치지 않도록 격리해야한다.

#### 4. 지속성(Durability)
트랜잭션을 성공적으로 마치면 결과가 항상 저장되어야 한다.

---

</details>



#### Q2. 다수 Transaction 경쟁 시 발생할 수 있는 문제를 설명해보오.

<details><summary style="font-size:15px">보기</summary>
  
---

#### 1. Dirty Read
다른 트랜잭션에 의해 수정됐지만 아직 커밋되지 않은 데이터를 읽는 것을 말한다. 변경 후 아직 커밋되지 않은 값을 읽었는데 변경을 가한 트랜잭션이 최종적으로 롤백된다면 그 값을 읽은 트랜잭션은 비일관된 상태에 놓이게 된다.

#### 2. Non-Repeatable Read
한 트랜잭션 내에서 같은 쿼리를 두 번 수행했는데, 그 사이에 다른 트랜잭션이 값을 수정 또는 삭제하는 바람에 두 쿼리 결과가 다르게 나타나는 현상을 말한다.

#### 3. Phantom Read
같은 쿼리를 수행했는데, 첫 번재 쿼리엔 없던 유령(phantom) 레코드가 두 번재 쿼리에서 나타나는 현상

---

</details>