# 第13回 Webエンジニアリング演習 レポート
## 学籍番号
4724214
## GETの一覧表示と入力欄の無効化
<img width="3840" height="2160" alt="image" src="https://github.com/user-attachments/assets/ab38b462-2445-47bf-be9e-fdf8d7e30356" />

## POSTによる追加の実装
<img width="3840" height="2160" alt="image" src="https://github.com/user-attachments/assets/9b7f8536-aa64-4aba-bc20-f1f6abc210b1" />

```
export function AddTodoForm({ onAdd }: AddTodoFormProps) {
const [title, setTitle] = useState<string>("");
const [error, setError] = useState<string>("");
return (
<form onSubmit={async (event) => {
event.preventDefault();
setError("");
try {
    onAdd(title);
    setTitle("");
} catch {
setError("追加できなかった");
}
}}>
```

## pageのState・Effect・関数Props
（説明・コード・確認結果）
## ボタン・Enter・再読み込みの確認
（説明・コード・確認結果）
