# How to use?
- You can put several docogen under your project (anywhere under your project directory).
- And then using the code in [`README.md`](https://github.com/toolbuddy/docogen/blob/master/README.md) to import `docogen` and generate your beautiful document.
- Hardly need to learn the format of `LaTeX` !

# Format of .docogen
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
                        table: table support (not support yet)
                        formula: Math equation/formula (not support yet)
                        code: code block (not support yet)
                        url: [web] restful api usage (not support yet)
                    */
                    data: [ // the body of content
                    // normal text & none type
                        {
                            info: "" // each pieces of words
                        }
                    // list structure 
                        {
                            name: "", // list item object
                            subitems: [ // sub structure
                                name: "",
                                subitems: {... } 
                            ]
                        }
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