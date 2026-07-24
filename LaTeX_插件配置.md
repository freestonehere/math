## 一、编译中文 $\LaTeX$ 插件配置

1. 所用插件 LaTeX Workshop
2. `.vscode/settings.json` 文件配置

```json
"[latex]": {
    "editor.formatOnPaste": false,
    "editor.suggestSelection": "recentlyUsedByPrefix"
},
"latex-workshop.latex.outDir": "%DIR%/build",
"latex-workshop.latex.autoBuild.run": "onSave",
"latex-workshop.latex.autoClean.run": "onBuilt",
"latex-workshop.latex.clean.fileTypes": [
    "*.aux", "*.bbl", "*.blg", "*.idx", "*.ind", "*.lof", "*.lot", "*.out", "*.toc",
    "*.acn", "*.acr", "*.alg", "*.glg", "*.glo", "*.gls", "*.ist", "*.fls", "*.log", "*.fdb_latexmk"
],
"latex-workshop.intellisense.biblatexJSON.replace": {},
"latex-workshop.latex.tools": [
    {
        "name": "latexmk",
        "command": "latexmk",
        "args": [
            "-synctex=1",
            "-interaction=nonstopmode",
            "-file-line-error",
            "-pdf",
            "-outdir=%OUTDIR%",
            "%DOC%"
        ],
        "env": {}
    },
    {
        "name": "lualatexmk",
        "command": "latexmk",
        "args": [
            "-synctex=1",
            "-interaction=nonstopmode",
            "-file-line-error",
            "-lualatex",
            "-outdir=%OUTDIR%",
            "%DOC%"
        ],
        "env": {}
    },
    {
        "name": "xelatexmk",
        "command": "latexmk",
        "args": [
            "-synctex=1",
            "-interaction=nonstopmode",
            "-file-line-error",
            "-xelatex",
            "-outdir=%OUTDIR%",
            "%DOC%"
        ],
        "env": {}
    },
    {
        "name": "latexmk_rconly",
        "command": "latexmk",
        "args": [
            "%DOC%"
        ],
        "env": {}
    },
    {
        "name": "pdflatex",
        "command": "pdflatex",
        "args": [
            "-synctex=1",
            "-interaction=nonstopmode",
            "-file-line-error",
            "%DOC%"
        ],
        "env": {}
    },
    {
        "name": "bibtex",
        "command": "bibtex",
        "args": [
            "%DOCFILE%"
        ],
        "env": {}
    },
    {
        "name": "rnw2tex",
        "command": "Rscript",
        "args": [
            "-e",
            "knitr::opts_knit$set(concordance = TRUE); knitr::knit('%DOCFILE_EXT%')"
        ],
        "env": {}
    },
    {
        "name": "jnw2tex",
        "command": "julia",
        "args": [
            "-e",
            "using Weave; weave(\"%DOC_EXT%\", doctype=\"tex\")"
        ],
        "env": {}
    },
    {
        "name": "jnw2texminted",
        "command": "julia",
        "args": [
            "-e",
            "using Weave; weave(\"%DOC_EXT%\", doctype=\"texminted\")"
        ],
        "env": {}
    },
    {
        "name": "pnw2tex",
        "command": "pweave",
        "args": [
            "-f",
            "tex",
            "%DOC_EXT%"
        ],
        "env": {}
    },
    {
        "name": "pnw2texminted",
        "command": "pweave",
        "args": [
            "-f",
            "texminted",
            "%DOC_EXT%"
        ],
        "env": {}
    },
    {
        "name": "tectonic",
        "command": "tectonic",
        "args": [
            "--synctex",
            "--keep-logs",
            "--print",
            "%DOC%.tex"
        ],
        "env": {}
    },
    {
        "name": "move-pdf",
        "command": "mv", 
        "args": [
            "%OUTDIR%/%DOCFILE%.pdf",
            "%DIR%/%DOCFILE%.pdf"
        ]
    }
],
"latex-workshop.latex.recipes": [
    {
        "name": "latexmk (xelatex)",
        "tools": [
            "xelatexmk",
            "move-pdf"
        ],
    },
    {
        "name": "latexmk",
        "tools": [
            "latexmk",
            "move-pdf"
        ]
    },
    {
        "name": "latexmk (latexmkrc)",
        "tools": [
            "latexmk_rconly",
            "move-pdf"
        ]
    },
    {
        "name": "latexmk (lualatex)",
        "tools": [
            "lualatexmk",
            "move-pdf"
        ]
    },
    {
        "name": "pdflatex -> bibtex -> pdflatex * 2",
        "tools": [
            "pdflatex",
            "bibtex",
            "pdflatex",
            "pdflatex",
            "move-pdf"
        ]
    },
    {
        "name": "Compile Rnw files",
        "tools": [
            "rnw2tex",
            "latexmk",
            "move-pdf"
        ]
    },
    {
        "name": "Compile Jnw files",
        "tools": [
            "jnw2tex",
            "latexmk",
            "move-pdf"
        ]
    },
    {
        "name": "Compile Pnw files",
        "tools": [
            "pnw2tex",
            "latexmk",
            "move-pdf"
        ]
    },
    {
        "name": "tectonic",
        "tools": [
            "tectonic",
            "move-pdf"
        ]
    }
],
```

## 二、编译英文 $\LaTeX$ 插件配置
1. 所用插件 LaTeX Workshop
2. `.vscode/settings.json` 文件配置
3. 其实就是 recipes 里面的顺序不一样，其他都没变

```json
// LaTeX Workshop 的 latexmk 或 pdflatex 在编译时，会切换工作目录到 outDir（即 build 文件夹）来运行。
// BibTeX 也在 build 目录中执行，因此它默认只会在 build 文件夹中查找 refs.bib，
// 而你的 .bib 文件通常放在项目根目录（与主 .tex 文件同级），所以 BibTeX 找不到它。
// ===> 解决办法：把 .bib 文件放到 build 目录中
{
    "latex-workshop.latex.outDir": "%DIR%/build",
    "latex-workshop.latex.autoBuild.run": "onSave",
    "latex-workshop.latex.autoClean.run": "onBuilt",
    "latex-workshop.latex.clean.fileTypes": [
        "*.aux", "*.bbl", "*.blg", "*.idx", "*.ind", "*.lof", "*.lot", "*.out", "*.toc",
        "*.acn", "*.acr", "*.alg", "*.glg", "*.glo", "*.gls", "*.ist", "*.fls", "*.log", "*.fdb_latexmk"
    ],
    "latex-workshop.intellisense.biblatexJSON.replace": {},
    "latex-workshop.latex.tools": [
        {
            "name": "latexmk",
            "command": "latexmk",
            "args": [
                "-synctex=1",
                "-interaction=nonstopmode",
                "-file-line-error",
                "-pdf",
                "-outdir=%OUTDIR%",
                "%DOC%"
            ],
            "env": {}
        },
        {
            "name": "lualatexmk",
            "command": "latexmk",
            "args": [
                "-synctex=1",
                "-interaction=nonstopmode",
                "-file-line-error",
                "-lualatex",
                "-outdir=%OUTDIR%",
                "%DOC%"
            ],
            "env": {}
        },
        {
            "name": "xelatexmk",
            "command": "latexmk",
            "args": [
                "-synctex=1",
                "-interaction=nonstopmode",
                "-file-line-error",
                "-xelatex",
                "-outdir=%OUTDIR%",
                "%DOC%"
            ],
            "env": {}
        },
        {
            "name": "latexmk_rconly",
            "command": "latexmk",
            "args": [
                "%DOC%"
            ],
            "env": {}
        },
        {
            "name": "pdflatex",
            "command": "pdflatex",
            "args": [
                "-synctex=1",
                "-interaction=nonstopmode",
                "-file-line-error",
                "%DOC%"
            ],
            "env": {}
        },
        {
            "name": "bibtex",
            "command": "bibtex",
            "args": [
                "%DOCFILE%"
            ],
            "env": {}
        },
        {
            "name": "rnw2tex",
            "command": "Rscript",
            "args": [
                "-e",
                "knitr::opts_knit$set(concordance = TRUE); knitr::knit('%DOCFILE_EXT%')"
            ],
            "env": {}
        },
        {
            "name": "jnw2tex",
            "command": "julia",
            "args": [
                "-e",
                "using Weave; weave(\"%DOC_EXT%\", doctype=\"tex\")"
            ],
            "env": {}
        },
        {
            "name": "jnw2texminted",
            "command": "julia",
            "args": [
                "-e",
                "using Weave; weave(\"%DOC_EXT%\", doctype=\"texminted\")"
            ],
            "env": {}
        },
        {
            "name": "pnw2tex",
            "command": "pweave",
            "args": [
                "-f",
                "tex",
                "%DOC_EXT%"
            ],
            "env": {}
        },
        {
            "name": "pnw2texminted",
            "command": "pweave",
            "args": [
                "-f",
                "texminted",
                "%DOC_EXT%"
            ],
            "env": {}
        },
        {
            "name": "tectonic",
            "command": "tectonic",
            "args": [
                "--synctex",
                "--keep-logs",
                "--print",
                "%DOC%.tex"
            ],
            "env": {}
        },
        {
            "name": "move-pdf",
            "command": "mv", 
            "args": [
                "%OUTDIR%/%DOCFILE%.pdf",
                "%DIR%/%DOCFILE%.pdf"
            ]
        }
    ],
    "latex-workshop.latex.recipes": [
        {
            "name": "pdflatex",
            "tools": [
                "latexmk",
                "move-pdf"
            ]
        },
        {
            "name": "latexmk (xelatex)",
            "tools": [
                "xelatexmk",
                "move-pdf"
            ]
        },
        {
            "name": "latexmk (latexmkrc)",
            "tools": [
                "latexmk_rconly",
                "move-pdf"
            ]
        },
        {
            "name": "latexmk (lualatex)",
            "tools": [
                "lualatexmk",
                "move-pdf"
            ]
        },
        {
            "name": "pdflatex -> bibtex -> pdflatex * 2",
            "tools": [
                "pdflatex",
                "bibtex",
                "pdflatex",
                "pdflatex",
                "move-pdf"
            ]
        },
        {
            "name": "Compile Rnw files",
            "tools": [
                "rnw2tex",
                "latexmk",
                "move-pdf"
            ]
        },
        {
            "name": "Compile Jnw files",
            "tools": [
                "jnw2tex",
                "latexmk",
                "move-pdf"
            ]
        },
        {
            "name": "Compile Pnw files",
            "tools": [
                "pnw2tex",
                "latexmk",
                "move-pdf"
            ]
        },
        {
            "name": "tectonic",
            "tools": [
                "tectonic",
                "move-pdf"
            ]
        }
    ]    
    
}
```