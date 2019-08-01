# Git Branch の構成方法

## 参考にするフレームワーク
Git Flow

参考  
https://www.sejuku.net/blog/74224
https://qiita.com/KosukeSone/items/514dd24828b485c69a05

## 概要
1. タスク、問題、バグ などを **全て** GitHub Issueに追加
※ Assigneesに作業担当者を指定する
1. タスク担当者はタスクを開始する時にローカルで develop branch から新しいブランチを作成
ここで、ブランチ名の命名規則は `feature/issue[IssueNum]`
ex)Issue番号8 => `feature/issue8`

 ```
 # git branch
 master
 * develop
 
 # git checkout -b feature/issue8
 Switched to a new branch 'feature/issue8'
 ```
1. 開発をする
1. 開発が全て終わったらリモートにpush
`git push origin feature/issue8`
1. GitHubのページでPull Requestを作成する
base: develop <- compare: feature/issue8 (作業したブランチを選択)
1. Scrum Managerに伝える（GitHubで担当者にしてもいいし、Slackに投げてもOK）
1. 次の開発へ

## 補足
Developブランチがない！
`git checkout -b develop origin/develop`

よくわかんなかったらSlackで聞いてね。