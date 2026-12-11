# Solidity

## 디렉터리 구성

| 디렉터리 | 주제 | 주요 내용 |
|---|---|---|
| `ERC-20/` | 토큰 표준 구현 | - `Token.sol`: ERC-20 핵심 인터페이스(`balanceOf`, `transfer`, `approve`, `allowance`, `transferFrom`, 이벤트) 직접 구현<br>- `WETH.sol`: ETH 래핑/언래핑(`deposit`, `withdraw`) 구현<br>- `Meme.sol`: 전송 시 개발자 수수료(10%)를 분리 정산하는 Fee-on-Transfer 패턴 구현 |
| `ERC-721/` | NFT 표준 기초 | - `NFT.sol`: OpenZeppelin `ERC721` 상속 및 `_baseURI()` 오버라이딩을 통한 `tokenURI` 구성 |
| `MY-FIRST-NFT/` | 테스트넷 배포 & 가스 최적화 | - Hardhat + Infura(Sepolia) + Pinata(IPFS 메타데이터) 기반 NFT 발행 실습<br>- `UkChart.sol`(표준 `ERC721` 개별 민팅) vs `UkChartERC721A.sol`(`ERC721A` 5개 배치 민팅, `gasUsed: 81,380`) 가스 효율 비교 및 OpenSea Testnet 연동 확인 |
| `AMM/` | DEX / AMM 원리 | - `Factory.sol`: 컨트랙트 기반 풀 생성 및 양방향 매핑(Factory 패턴)<br>- `Exchange.sol`: 유동성 공급/회수(`addLiquidity`, `removeLiquidity`), 0.3% 스왑 수수료, 슬리피지 가드(`minTokens`, `maxEtherAmount`), Uniswap V2/V3 수수료 구조 메모 |

---

## 환경 및 스택

- **Language**: Solidity (`0.8.20`, `0.8.25`), JavaScript (Node.js)
- **Framework & Libraries**: Hardhat, OpenZeppelin Contracts, ERC721A
- **Infra / Tools**: Sepolia Testnet, Infura, Pinata (IPFS)

---

## 참고 자료

- **ERC-20 (Token Standard)**: https://eips.ethereum.org/EIPS/eip-20
- **ERC-721 (Non-Fungible Token Standard)**: https://eips.ethereum.org/EIPS/eip-721
- **ERC-721A**: https://www.azuki.com/erc721a · https://github.com/chiru-labs/ERC721A
- **Infura**: https://app.infura.io/
- **Pinata (IPFS)**: https://app.pinata.cloud
