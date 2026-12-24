# dabar YAHUAH

Search **86 titles** offline from your terminal after setup. The **base 66 books** work immediately. One command adds **20 more titles** from the Aingel Chronicles Standard Edition, including 1 Enoch, Jubilees and Sirach.

Look up a verse, search part of a word, or compare editions. [Search all 86 titles in your browser](https://spectrascope.net/dabar/) without installing anything.

**In the terminal**

[![Dabar displays Colossians 3:23 and highlights a phrase in Proverbs 3:5 with one verse before and after](docs/dabar-terminal.png)](#start-here)

**[In your browser](https://spectrascope.net/dabar/)**

[![Dabar web search showing Proverbs 3:5 highlighted between verses 4 and 6, with the context selector and Copy passage button](docs/dabar-web-search.png)](https://spectrascope.net/dabar/)

**No PDF downloads or conversion required.** The searchable text is ready to use. [How the books are prepared](#how-the-books-are-prepared) · [Search examples](#search-examples) · [Source credits](SOURCES.md)

## Start here

Choose **Code → Download ZIP** on GitHub, extract it, and open a terminal in the folder containing `dabar`. Use Python 3.9 or newer. There are no pip packages, PDF converters, accounts or API keys.

```sh
python3 dabar Colossians 3:23
```

On macOS and Linux, run `chmod +x dabar` once to use `./dabar` as shorthand for `python3 dabar`. On Windows, use `py -3 dabar` in place of either command.

### Install all three sources

With Git 2.34 or newer and internet access, run once in the extracted folder.

```sh
python3 dabar --setup
```

Once setup finishes, try a verse from Enoch or compare Colossians across editions.

```sh
python3 dabar Enoch 1:1
python3 dabar -c all Colossians 3:23
```

## How the books are prepared

| Source | How the text gets into Dabar |
| --- | --- |
| Dâbâr Yahuah | We used `pdftotext` to extract 65 books from the [original PDFs](pdfs.tsv) before packaging the app. |
| The Restored Word Bible | We extracted Esther from pages 476–483 and added verse references for lookup. |
| Aingel Chronicles, Standard Edition | `--setup` uses Git to fetch the publisher’s HTML chapters at a fixed revision. Python reads the numbered passages, builds local indexes in `.local/`, and removes the temporary checkout. |

The base 66 books are stored in two tab-separated text files. [books/sentence.tsv](books/sentence.tsv) powers sentence searches. [books/verse.tsv](books/verse.tsv) powers direct lookups and verse context. Both include scripture text, book identifiers, references and original PDF page numbers.

**Only the Aingel Chronicles collection needs a download during setup.** Afterward, all searches work offline. Running setup again skips an installed collection. If setup fails, check `git --version`, your internet connection and folder write access, then retry. The base 66 books remain available.

## Search examples

| Command | Result |
| --- | --- |
| `./dabar Colossians 3:23` | Look up a verse |
| `./dabar -C 2 "1 John 4:8"` | Read two verses on either side |
| `./dabar approv` | Match part of a word anywhere |
| `./dabar -w approve` | Match only the whole word |
| `./dabar -a faith works` | Find both terms in either order |
| `./dabar -b Tehillim shepherd` | Limit the search to Psalms |
| `./dabar -v -n 0 "fear not"` | Show every matching verse |
| `./dabar --books` | List available titles |
| `./dabar --sources` | Read credits and reuse terms |

Search ignores case and accents. By default it returns up to ten matching sentences. Context options switch to verses unless you add `-s`. The `>` marker identifies a match. Run `./dabar --help` for all options.

## Choose a collection

- **mixed** is the default. After setup it adds Ethiopian passages to the bundled books without repeating shared books.
- **dabar** searches 65 Dâbâr Yahuah books and Esther from Truth Carriers Ministry.
- **ethiopian** searches the Aingel Chronicles Standard Edition after setup.
- **all** searches both editions after setup, including parallel passages.

After setup, `./dabar --books` lists all 86 searchable titles. The Ethiopian edition groups them into **81 entries** under `./dabar -c ethiopian --books`. For example, it lists Ezra and Nehemiah together.

## Sharing

Read [source credits and permissions](SOURCES.md) before sharing. This is an independent, noncommercial package. Esther is licensed under CC BY-NC-ND 4.0. Keep the source notices with the text. The Ethiopian indexes in `.local/` are for local use. To share a clean copy, use the original public ZIP or a Git archive of the tracked files. Keep the script, books folder and metadata together.
