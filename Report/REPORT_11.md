# 第11回 Webエンジニアリング演習 レポート
## 学籍番号
4724214
## ServerとClientの分担図
ToggleButtonはクライアントサイドで動作する

<img width="3840" height="2160" alt="image" src="https://github.com/user-attachments/assets/c2d32e5b-a918-46b4-b106-585d9e085283" />



## Propsの型と境界を置いた理由
```
"use client";

type ToggleButtonProps = {
    id: number;
    completed: boolean;
}
```
クライアントサイドで動作する必要があるから

## 入力とクリックの確認
<img width="3840" height="2160" alt="image" src="https://github.com/user-attachments/assets/dda52e4e-b06f-46f1-846b-4a1608a7d1e6" />


ソースコード
```
"use client";

type ToggleButtonProps = {
    id: number;
    completed: boolean;
}

export function ToggleButton({id, completed}: ToggleButtonProps) {
    const label = completed ? "未完了に戻す" : "完了にする";
    
    const handleClick = () => {
        console.log(id)
    }

    return (
        <button type="button" onClick={handleClick}>
            {label}
        </button>
    );
}
```
