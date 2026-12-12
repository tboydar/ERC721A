# ERC721A · Solidity 合約閱讀索引

這份早期版本只收錄 [ERC721A.sol](ERC721A.sol)。閱讀批次鑄造的實作時，可以先對照代幣總量、持有人查詢與轉移的處理方式。

| 主題 | 合約位置 |
| --- | --- |
| 合約繼承與初始化 | [合約宣告](ERC721A.sol#L23) · [建構函式](ERC721A.sol#L70) |
| 數量與索引 | [totalSupply](ERC721A.sol#L84) · [tokenOfOwnerByIndex](ERC721A.sol#L101) |
| 持有人與轉移 | [ownerOf](ERC721A.sol#L184) · [transferFrom](ERC721A.sol#L283) |
| 批次鑄造 | [_safeMint 的兩個版本](ERC721A.sol#L329-L343) |

檔頭標示 MIT 授權並匯入 OpenZeppelin 介面。此快照未附相依版本鎖檔、測試或部署設定。

## 為什麼中間一筆改變，後一格也要補資料？

用 A、B 代表兩個虛構持有人，假設批次上限至少為 3。只看資料結構，從空白狀態推演三個連續編號。

| 狀態 | `_ownerships` 的第 0、1、2 格 | 依序查詢編號 0 至 2 的 `ownerOf` 結果 |
| --- | --- | --- |
| 同一批編號都屬於 A | A、空、空 | A、A、A |
| 編號 1 改屬 B | A、B、A | A、B、A |

[批次建立](ERC721A.sol#L343-L375)只記錄起點，[`ownershipOf`](ERC721A.sol#L159-L181)由目標編號往回找最近的持有人紀錄。[`_transfer`](ERC721A.sol#L414-L429)確認下一個編號已存在且尚未記錄持有人時，會補回原持有人。若少了這一步，查詢編號 2 就可能先找到 B。可用 [ERC-721 對 `ownerOf` 的定義](https://eips.ethereum.org/EIPS/eip-721)核對每一格的預期結果。

本倉庫是 [chiru-labs/ERC721A](https://github.com/chiru-labs/ERC721A) 的 fork。
