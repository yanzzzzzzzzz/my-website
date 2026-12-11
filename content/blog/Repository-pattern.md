---
title: 設計模式:Repository Pattern
date: 2022-11-28 11:03:36
tags: [Design Patterns]
---

## 問題

* 應用程式都有資料存取需求，大多使用關聯式資料庫，使用如ADO.NET, OLE DB...介面，再搭配SQL指令來操作資料
* 過往小型應用程式資料來源通常來自資料庫, 但現在提倡分散式, 雲端化的情況下, 資料來源具有多樣性
* 傳統做法:應用程式邏輯與資料存取介面緊密結合, 會提高整合資料的難度

## 使用時機

* 資料來源需要有任意抽換的功能
* 抽離對DB操作的功能到Repository
<!--more-->
## Repository 模式

Layered Architecture:
View ⇆ Controller ⇆ Service ⇆ Repository ⇆ Model

* View:資料呈現頁面
* Controller:API的接口
* Service:處裡商業邏輯, 電商有購物、付款邏輯;金融有存錢、轉帳邏輯
* Repository:資料庫操作&資料處理
* Model:資料與DAO的Mapping

為了達到抽換的功能, 使用Interface來達到這個特性, 可以分成泛型跟客製化介面

## 泛型與客製化Interface

* 泛型IRepository:
所有Repository使用同一個Interface, 僅實作[CRUD](https://zh.wikipedia.org/zh-tw/%E5%A2%9E%E5%88%AA%E6%9F%A5%E6%94%B9), 如果資料庫操作不複雜,　使用泛型方式有效減少重複撰寫的程式碼

```C#
public interface IGenericRepository<T>
{
    Task Create(T entity);
    Task<List<T>> GetAll();
    Task Update(T entity);
    Task Delete(int id);
}
```

* 客製化IRepository:
針對特定資料Mapping並封裝這些過程, 提高彈性

```C#
public interface IBlogRepository
{
  // define interface
}

public class BlogRepository : IBlogRepository
{
  // implement interfaces
}

public interface ICommentRepository
{
  // define interface
}

public class CommentRepository : ICommentRepository
{
  // implement interfaces
}
```

## 範例：查詢已發布的文章 {#實快速切換dapper與ef操作}

假設部落格只能顯示已發布文章的標題。`IBlogRepository` 定義如何依編號取得文章，`BlogService` 負責判斷文章能否公開。這個範例用記憶體存放兩篇文章，方便直接執行。

把下面的程式貼到 .NET Console 專案的 `Program.cs`，再執行 `dotnet run`。

```csharp
using System;
using System.Collections.Generic;

IBlogRepository repository = new InMemoryBlogRepository();
var service = new BlogService(repository);

Console.WriteLine(service.GetPublishedTitle(1) ?? "文章未公開");
Console.WriteLine(service.GetPublishedTitle(2) ?? "文章未公開");

public record BlogPost(int Id, string Title, bool IsPublished);

public interface IBlogRepository
{
    BlogPost? FindById(int id);
}

public sealed class InMemoryBlogRepository : IBlogRepository
{
    private readonly Dictionary<int, BlogPost> posts = new()
    {
        [1] = new BlogPost(1, "認識 Repository Pattern", true),
        [2] = new BlogPost(2, "下一篇文章", false)
    };

    public BlogPost? FindById(int id)
    {
        return posts.TryGetValue(id, out var post) ? post : null;
    }
}

public sealed class BlogService
{
    private readonly IBlogRepository repository;

    public BlogService(IBlogRepository repository)
    {
        this.repository = repository;
    }

    public string? GetPublishedTitle(int id)
    {
        var post = repository.FindById(id);
        return post is { IsPublished: true } ? post.Title : null;
    }
}
```

執行結果如下。

```text
認識 Repository Pattern
文章未公開
```

如果之後要從資料庫讀取文章，可以用 Dapper 或 EF Core 實作同一個 `IBlogRepository`，再把新的實作注入 `BlogService`。文章是否公開的判斷仍由服務層處理。

## 解決了甚麼

* 上層的服務 (Service) 只要關心 Repository 的抽象化 API, 並且當資料來源變更時, 使用DI抽換掉Repository API 的實作就好
* 減少重複撰寫查詢邏輯
