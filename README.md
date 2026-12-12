# ERC721A · Solidity 合約閱讀索引

這份早期版本只收錄 [ERC721A.sol](ERC721A.sol)。閱讀批次鑄造的實作時，可以先對照代幣總量、持有人查詢與轉移的處理方式。

| 主題 | 合約位置 |
| --- | --- |
| 合約繼承與初始化 | [合約宣告](ERC721A.sol#L23) · [建構函式](ERC721A.sol#L70) |
| 數量與索引 | [totalSupply](ERC721A.sol#L84) · [tokenOfOwnerByIndex](ERC721A.sol#L101) |
| 持有人與轉移 | [ownerOf](ERC721A.sol#L184) · [transferFrom](ERC721A.sol#L283) |
| 批次鑄造 | [_safeMint 的兩個版本](ERC721A.sol#L329-L343) |

檔頭標示 MIT 授權並匯入 OpenZeppelin 介面。此快照未附相依版本鎖檔、測試或部署設定。

本倉庫是 [chiru-labs/ERC721A](https://github.com/chiru-labs/ERC721A) 的 fork。
