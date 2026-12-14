# 第12回 Webエンジニアリング演習 レポート
## 学籍番号
 4724214
## Promiseとawaitの役割
Promiseはあとで結果がでる処理を担うオブジェクトを生成する。
そしてawaitはPromiseの戻り値がくるまで待機する。

## 4状態と表示ファイルの対応

読み込み状態

<img width="3840" height="2160" alt="image" src="https://github.com/user-attachments/assets/2cad58d7-08bc-482f-b739-9070f5ef8f13" />

return todos;
<img width="3840" height="2160" alt="image" src="https://github.com/user-attachments/assets/9773fa68-89ec-4f35-bf69-925c2527ea11" />

return []
<img width="3840" height="2160" alt="image" src="https://github.com/user-attachments/assets/674f3729-756d-453a-9e40-7896d1cb245d" />

throw new Error("todoリストの取得に失敗しました。");
<img width="3840" height="2160" alt="image" src="https://github.com/user-attachments/assets/173daab8-9712-4b82-a0b8-69173e071b32" />



## 0件表示の実装と確認

```
const todos = await getTodos();
return (
<main>
<h1>TODO</h1>
<AddTodoForm />
<TodoList todos={todos} />
{todos.length === 0
? <p>登録されているTODOはない。</p>
: <TodoList todos={todos} />}
</main>
);
}
```














