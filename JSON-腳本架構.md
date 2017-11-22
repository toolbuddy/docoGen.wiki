[回中文 wiki 文檔首頁](https://github.com/toolbuddy/docoGen/wiki/%E4%B8%AD%E6%96%87-wiki-%E9%A0%81%E9%9D%A2)

- [架構概觀](#架構概觀)
- [`.docogen` 主要部份](#主要部份)
- [`.docogen` 可延展部份](#可延展部份)
- [`article` 詳細功能介紹](#詳細功能介紹)
    - [title](#title)
    - [priority](#priority)
    - [content](#content)
        - data
            - [none](#none)
            - [text](#text)
            - [list](#list)
            - [table](#table)
            - [formula](#formula)
            - [code](#code)
            - [figure(inside, in `data` section)](#figure)
            - [web-restful-api](#web-restful-api)
        - [figure(outside, in same layer with `data` section)](#figure-outside)
        - [subarticle](#subarticle)

---
---

# 架構概觀
* docoGen 的架構是由 `JSON` 格式所構成，並且其副檔名為 `.docogen`
* 而在版本 `0.1.0` 以後，系統上可支援 `markdown` 格式來做腳本格式支援
* docoGen 可以分為兩個部份： `主要部份` 以及 `可延展部份`
    * 後面部份會為這些做詳細的介紹
* 完整的展示[連結](https://github.com/toolbuddy/docoGen/tree/master/test/script)
```js
// docoGen 的大架構如下：
{
    title: ... ,
    options: ...,
    author: [ ... ],
    article: [ ... ],
    reference: [ ... ]
}
```

# 主要部份
* 若你有***多個*** docogen 腳本檔案，則只需要有一個俱備這個部份即可
* 主要項目有：
    * `title`：整個文件的開頭標題
    * `options`：其他的一些對於文件的 config 設定
        * `type`： LaTeX document type. 目前支援有 `article`、`report`、`IEEEtran`、`proc`
        * `version`：（可有可無）此文件版本號
    ```js
    {
    ...
        title: "My Title",
        options: {
            type: "article",
            version: "0.0.1"
            , ...
        }
    }
    ```
    - `author`: 該文件的作者，以及共同作者欄位（支援多個欄位）
    ```js
    {
    ...
        author: [
            {
                name: "author 1",
                email: "...",
                phone: "...",
                website: "..."
            }, ...
        ]
    }
    ```
    - `abstract`: 開頭的簡介部份，採用 string array 的方式做使用
    ```js
    {
    ...
        /* using string array */
        abstract: [
            "sentence 1"
            ,"sentence 2"
            , ...
        ]
    }
    ```
    - `article[optional]`：可延展的部份，數量不限，看使用者做加減（下面有詳細介紹）
    - `reference[optional]`：為 LaTeX 之後 Reference （a.k.a 延伸閱讀）地方

# 可延展部份
* 這些腳本內容跟上面不一樣，只有`article`存在
* 可以隨便放在目標資料夾底下的任何位置（比如想針對每個專案內資料夾做說明，可以放在該資料夾底下）
* 當你使用 docoGen 來產生 LaTeX 文件檔時，docoGen 會去收集位於目標專案資料夾下收集所有的 `.docogen` 檔案，並且可以依據 docogen
 檔案裏面的 article 做合併；而由於這些分檔都是可延展部份，所以只有 article 這一個 array object 存在，docoGen 會依據該 article 的 priority 做***排序***，讓最後的文本可以依據你想要的模式來做排序
* 可延展部份的項目有：
    - `article`: 為 array object，裝有多個文件檔
    - `reference`: 使用 LaTeX 格式 `\\cite{...(reference_name)}` 在一般的字串中，便可以再文本中做到 LaTeX 支援的 cite 的功能！而 cite 的內容就放在這個部份（可以隨便放，之後也都會合併在一起）

# 詳細功能介紹
* 在這個部份，我們會展示 `docogen` 的詳細內容
* 並且隨著 docoGen 的更新，會持續更新再這裡
## title
* 每個文章的開頭標題
## priority
* 前面提到的，由於支援分檔，所以提供一個可以讓使用者對不同文章做到排序的功能
* 而 priority 的大小可以從負整數到正整數，不管如何，排序會從小排到大

***

## content
* 每個 `article` 的 element 接會儲存其內容再這個項目，為 array object
* 透過 field `name` 來指定此 content 的標題
* 並且把主要內容存在 field `data` 的 array object 中（所以 data 內都為相同的格式）
* 由 field `type` 來指定該 data 內的格式
* 接下來就詳細介紹 type 的種類：
### none
* `none`: 單純做文字的增加
```js
// content with "none"
{
    name: "content title",
    type: "none",
    data: [
        { info: "your word here" },
        { info: "..." }, ...
    ]
}
```
### text
* `text`: 為 unordered list 的格式，每個於 data 中的 element 都會是一個 unordered list item
```js
// content with "text" (格式與 none type 相同)
{
    name: "content title",
    type: "text",
    data: [
        { info: "your word here" },
        { info: "..." }, ...
    ]
}
```
### list
* `list`: 支援 list 格式
     * 每個 `name` 欄位表示 list 的內容
     * 同一層 array 的 element 為同一層的 list
     * 若要在某個 list 加上子項目，則使用 `subitems` 的 array object 來加入一層子項目；若沒有的話，則可以不需要加這項 `subitmes` 欄位
     * e.g. 
     ```
     {
         name: "List 1",
         subitems: []
     },{
         name: "List 2"
     }
     ```
### table
- using our table style. 
- the necessary attributes:
    - column name
    - colum size(by the length of data)
    - tablen title
    - each column value(array)
```
{
    name: "content title",
    type: "table",
    data: [
        { 
             title: "Col 1 title",
             value: [ "Col-1-value1", "Col-1-value2", "Col-1-value3" ]
        },
        { ... }
    ]
}
```

### formula
- support `info`, `inline`, `display` and `equation` 4 categories.
    - `info`: normal words
    - `inline`: inline mode of mathematic representation.
    - `display`: display mode of mathematic representation.
    - `equation`: enclose by {equation} tag.
- you can also merge those field together (any combination with 4 type) within one block, and it will be in the order of `info` -> `inline` -> `display` -> `equation`.
```
{
    name: "content title",
    type: "formula",
    data: [
        { info: "normal sentence(doesn't contain any mathmetic equation)" },
        { inline: "math equation(with "( )"), e.g. \(x^2 + y^2 = z^2\) },
        { display: "math equation(with "[ ]"), e.g. \[ x^n + y^n = z^n \])" },
        { equation: "math equation(which will be enclose by \begin{equation} tag)" },
        // Merged format -> 
        {
           info: ...,
           display: ...
        }
    ]
}
```

### code
- support 2 type of format, if you want to include a large example, you can use `src` field; And if you just want to show a small instance, you can use `raw` field. (See the example down below)
- after `0.1.3`, relative code file path is available!
- **Reminder:** default value of `flag` is `rel` (relative)!
```
{
    name: "content title",
    type: "code",
    data: [
        { 
             // Type 1
             lang: "your language (e.g. C, C++, matlab, ... etc)",
             caption: "your caption about the following instance",
             src: "the absolute path to your code"
        },
        { 
             // Type 2
             lang: "your language (e.g. C, C++, matlab, ... etc)",
             caption: "your caption about the following instance",
             raw: "put your code content directly"
        },
        { 
             // Type 3 (relative usage)
             lang: "your language (e.g. C, C++, matlab, ... etc)",
             flag: "rel"
             caption: "your caption about the following instance",
             src: "the relative path to your code"
        },
        { ... }
    ]
}
```
### figure
* This `figure`(array) field let you put your image/figure to support your thesis/argument.
* Absolutive/Relative Support. (On windows, pdfLaTeX need absolutive path; So in docoGen engine, we will do that for you)
* flag: `rel/abs`
* Need to set the flag (default value is `rel`, if this field left blank)
    * If flag is `abs`, we will directly use the `path` (without path resolving)
    * If flag is `rel`, we will ***base on the script location*** and do the path resolving.
* The format have:
```
{
    name: "title image/figure",
    type: "figure",
    data: [
        {
            path: "absolute path of your image",
            flag: "abs/rel",
            align: "alignment method of your image",
            size: "size of your image",
            caption: "caption of image/figure"
        }, { ... }
    ]
}
```

### web-restful-api
* Web extension support
```
{
    name: "Restful api support",
    type: "web-restful-api",
    data: [
        {
            method: "GET/POST",
            usage: "usage of this url/function",
            url: "api url goes here(e.g. http://...)",
            description: "detail of this url/function",
            field: [ { name: "parameter field name", type: "parameter data type"}, ... ],
            error: [ "error msg 1", "error msg 2", ... ],
            success: [ "success msg 1", "success msg 2", ... ],
        }, { ... }
    ]
}
```

***

## figure (outside)
* Same functionality as the figure inside content.
```
{
    ...
    figure: [
        {
            path: "absolute path of your image",
            flag: "abs/rel",
            align: "alignment method of your image",
            size: "size of your image",
            caption: "caption of image/figure"
        }, { ... }
    ]
}
```

## subarticle
* If your article still want to discuss more deeper, then just add the same structure introduced above in this field, and the docogen will put it into subsection and go on.
* subarticle of subarticle is available too!
