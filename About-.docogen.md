# Outline
- [How to use?](https://github.com/toolbuddy/docogen/wiki/About-.docogen#how-to-use)
- [What docogen can do?](https://github.com/toolbuddy/docogen/wiki/About-.docogen#what-can-docogen-do)
- [Docogen Editor](https://github.com/toolbuddy/docogen/wiki/About-.docogen#docogen-editor)
- [Overview of .docogen format](https://github.com/toolbuddy/docogen/wiki/About-.docogen#overview-of-docogen-format)
- [Main Structure of .docogen](https://github.com/toolbuddy/docogen/wiki/About-.docogen#main-structure-of-docogen)
- [Optional(Extendable) Structure](https://github.com/toolbuddy/docogen/wiki/About-.docogen#optional-structure)
- [Detail of article](https://github.com/toolbuddy/docogen/wiki/About-.docogen#detail-of-article)
    - [title](https://github.com/toolbuddy/docogen/wiki/About-.docogen#title)
    - [priority](https://github.com/toolbuddy/docogen/wiki/About-.docogen#priority)
    - [content](https://github.com/toolbuddy/docogen/wiki/About-.docogen#content)
        - [none](https://github.com/toolbuddy/docogen/wiki/About-.docogen#none)
        - [text](https://github.com/toolbuddy/docogen/wiki/About-.docogen#text)
        - [list](https://github.com/toolbuddy/docogen/wiki/About-.docogen#list)
        - [table](https://github.com/toolbuddy/docogen/wiki/About-.docogen#table)
        - [formula](https://github.com/toolbuddy/docogen/wiki/About-.docogen#formula)
        - [code](https://github.com/toolbuddy/docogen/wiki/About-.docogen#code)
        - [figure](https://github.com/toolbuddy/docogen/wiki/About-.docogen#figure)
        - [web-restful-api](https://github.com/toolbuddy/docogen/wiki/About-.docogen#web-restful-api)
    - [figure(outside)](https://github.com/toolbuddy/docogen/wiki/About-.docogen#figure-outside)
    - [subarticle](https://github.com/toolbuddy/docogen/wiki/About-.docogen#subarticle)

***

# How to use?
- You can put `several docogen files` under your project (anywhere under your project directory).
- And then using the code in [`README.md`](https://github.com/toolbuddy/docogen/blob/master/README.md) to import `docogen` and generate your beautiful document.
- Or you can see the [testbed here](https://github.com/toolbuddy/docogen/tree/master/test) with complete result and docogen script!
- Hardly need to learn the format of `LaTeX` !

# What can docogen do?
- User only need to write the configure files(`*.docogen`), and then the `docogen` program will gather all and parse to `latex`, `md`, even `website` for your project/product.
- ***`.docogen` has the same format of `.json`, you can edit a `.json` files first, and then change files extension to `.docogen`***
- docoGen support **multiple** docoGen scripts! Only need to have one main script which contains main structure, and the other can be separated scripts which contain article(See the structure below!), which is more readable!
- You only need to specify the directory to docoGen, and system will generate those document for you!

# Docogen Editor
- Helper tool to let user more easier edit the docogen file.
- [Source code(ongoing)](https://github.com/toolbuddy/docogen-editor)
    - Built by electron, easy to work on multiple platforms.
    - Using GUI interface to let user generate the `.docogen` files.

# Overview of .docogen format
```js
{
    title: "",
    options: {
        type:"article"  // [Latex only] The document type. (e.g. IEEEtran, article)
    },
    author: [ // author & collaborator information
        {
            name: "",
            email: "",
            org: "",
            phone: "",
            website: ""
        }
    ],
    abstract:{  // abstract goes here, using separated pieces to form the block
        content: [
            "I went down to the river,"
            , "I set down on the bank."
            , "I tried to think but couldn't,"
            , "So I jumped in and sank."
        ]
    },
    article: [ // main articles go here. (Using priority to sort)
        {
            title: "", // Title of each article
            priority: "", // The sorting dependency
            content: [  // content in this article
                {
                    name: "", // subtitle in this article
                    type: "", // Type of this content (Support several format)
                    /* Supported format
                        text : normal text
                        none : normal text ( without "subsection" , "section" on its title ) 
                        list: list structure
                        table: table support 
                        formula: Math equation/formula 
                        code: code block 
                        // website will base on existed structure to generate!
                    */
                    data: [ // the body of content
                        { ... }
                    ],
                    figure: [  // image support
                        {
                            path: "", // absolute path of image in your computer
                            align: "", // alignment 
                            size: "" // size of your image
                        }
                    ], 
                    subarticle: [ // same as above
                        {
                            name: "Why we create Docogen?",
                            content: [
                                {
                                    type: "text",
                                    info: [
                                        {
                                        ... (same as above)
                                        }
                                    ]
                                    figure: [
                                        ... (same as above)
                                    ]
                                }
                            ]
                        }
                    ]
                }
            ]
        }
    ],
    reference: [ // references go here
        {
            name: "", // tag of this reference
            content: "" // content of this reference
        }
    ]
}
```

# Main structure of `.docogen`
- If you have multiple docogen files, only one file need to include this structure.
- Elements of Main structure
    - `title`: the big title of generated paper.
    - `options`: some optional configuration of generating work.
        - `type`: the type of LaTeX paper.
    ```js
    {
    ...
        /* only used in LaTeX */
        options: [
            type: "article"
            , ...
        ]
    }
    ```
    - `author`: the author/collaborator of this paper.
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
    - `abstract`: some words/sentences of this paper.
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
    - `article[optional]`
    - `reference[optional]`

# Optional structure 
- Those elements can be placed at any docogen file under your project.
- When using module `docogen` to generate document page/pdf, the docogen system will collect and merge all the docogen files, and using `priority` in your `article` to sort those merged article.
- Elements of Optional structure
    - `article`: different kinds of content.
    - `reference`: using `\\cite{...(reference_name)}` in the content and then can use reference! And you can put your reference in any docogen file.

# Detail of article
* In this section, we will show you the functionality of each field in docogen.
* And it will continuously being modified, updated.
## title
* Title of this article.
## priority
* Because we support user using multiple docogen files at once, so we create priority to represent the order of article.
* The priority order can range from negative number to positive number, any number you pick, the docoGen will sort them by priority. (from positive to negative)

***

## content
* Each `article` element will store the main data/info object in `content` field.
* Have `name` field to specify the title of this content.
* And put the data object into `data` field, using `type` field to decide which storage format of `data` field would be.
* Next, we will discuss `type` of content.
### none
* `none`: only enlarge the `name` field, and then append the `data[...].info`(text) ( in `data`(array) ) under this title.
```js
// content with "none"
{
    name: "content title",
    type: "none",
    data: [
        { info: "your word here" }
    ]
}
```
### text
* `text`: Treat as unordered list in LaTeX, and each `data[...].info` equal to an item in this part of content.
```js
// content with "text" (almost same as "none" type)
{
    name: "content title",
    type: "text",
    data: [
        { info: "your word here" }
    ]
}
```
### list
* `list`: here comes the format of list 
     * Each `name` represent as one item of list, and in the same array will in same layer of list structure.
     * If one list item have the subitems of it, just using the same structure in `subitems`. Otherwise, don't need to add `subitems` field.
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