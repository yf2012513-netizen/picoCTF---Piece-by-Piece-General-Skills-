### picoCTF - Piece by Piece (General Skills)

### Solution / 解法

bash

    # 1. Combine the split files into one ZIP file / 分割ファイルを1つのZIPに結合
    ctf-player@pico-chall$ cat part_* > flag.zip
    
    # 2. Unzip the archive (Password: supersecret) / パスワード「supersecret」で解凍
    ctf-player@pico-chall$ unzip flag.zip
    Archive:  flag.zip
    [flag.zip] flag.txt password: 
     extracting: flag.txt
    
    # 3. Display the flag / フラグを表示
    ctf-player@pico-chall$ cat flag.txt
    [picoCTF FLAG HIDDEN]
    

コードは注意してご使用ください。

* * *

### Explanation / 解説

### English

1.  **Combine**: Used the `cat` command with a wildcard (`part_*`) and redirection (`>`) to efficiently merge all five split files into a single `flag.zip`.
2.  **Extract**: Used `unzip` and entered the password `supersecret` to extract `flag.txt`.
3.  **Get Flag**: Read `flag.txt` using `cat` to obtain the final flag.

### 日本語

1.  **結合**: `cat part_* > flag.zip` を実行し、ワイルドカード（`*`）とリダイレクト（`>`）を使って5つの分割ファイルを一瞬で1つのZIPファイルにまとめました。
2.  **解凍**: `unzip` コマンドを実行し、指定されたパスワード `supersecret` を入力して `flag.txt` を抽出しました。
3.  **獲得**: `cat flag.txt` で中身を表示し、フラグを獲得しました。
