### picoCTF - Piece by Piece (General Skills)

### Solution / 解法

bash

    # 1. Combine the split files into one ZIP file / 分割ファイルを1つのZIPに結合
    ctf-player@pico-chall$ cat part_* > flag.zip
    
    # 2. Unzip the archive (Password found in instructions.txt: supersecret) / パスワード「supersecret」で解凍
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

1.  **Combine**: Merged the five split files in the home directory into a single `flag.zip` using the `cat` command with a wildcard (`part_*`) and redirection (`>`).
2.  **Extract**: Extracted `flag.txt` using the `unzip` command. The password `supersecret` was obtained from the static hint provided in the challenge's `instructions.txt`.
3.  **Get Flag**: Displayed the contents of `flag.txt` using `cat` to successfully retrieve the flag.

### 日本語

1.  **結合**: ホームディレクトリに散らばる5つの分割ファイルを、`cat part_* > flag.zip` を用いて1つのZIPファイルにまとめました。
2.  **解凍**: `unzip` コマンドを実行し、問題の `instructions.txt` に記載されていた固定パスワード `supersecret` を入力して `flag.txt` を解凍しました。
3.  **獲得**: `cat flag.txt` を実行して、無事にフラグを獲得しました。
