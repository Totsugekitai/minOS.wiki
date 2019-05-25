# UEFI OS loader

## 資料

[UEFI Specification 2.8](https://uefi.org/sites/default/files/resources/UEFI_Spec_2_8_final.pdf)

## Protocolの扱い方

`EFI_HOGE_PROTOCOL` があるとする

まずは `EFI_HOGE_PROTOCOL hoge` を宣言する

`EFI_BOOT_SERVICES` のグローバル変数 `gBS` を読み込む

`EFI_BOOT_SERVICES` 構造体のメンバ関数 `LocateProtocol` を用いて `hoge` のProtocolを有効化する

こんな雰囲気、詳しくは資料の `EFI_BOOT_SERVICES.LocateProtocol()` 参照

```c
EFI_HOGE_PROTOCOL hoge = NULL;
EFI_GUID hoge_guid = EFI_HOGE_PROTOCOL_GUID;
gBS->LocateProtocol(hoge_guid, NULL, hoge);
```

## loader がやること

1. ファイルシステムのルートディレクトリを開く
2. カーネルのファイルを開く
3. カーネルのプログラムをメモリ上に配置
4. フレームバッファの取得
5. ExitBootServicesでUEFI環境を抜ける
6. カーネルプログラムにジャンプ

### 1. ファイルシステムのルートディレクトリを開く

`EFI_SIMPLE_FILE_SYSTEM_PROTOCOL` を使う

`LocateProtocol` で有効化した後、 `EFI_SIMPLE_FILE_SYSTEM_PROTOCOL.Open()` でディレクトリを開く

### 2. カーネルのファイルを開く

