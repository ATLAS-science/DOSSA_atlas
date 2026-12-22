# DOSSA Authors Atlas

**Open the atlas: https://atlas-science.github.io/DOSSA_atlas/**

A map of the people of **DOSSA, the International Workshop on Domain Specific System Architecture**: a workshop on machines made for one kind of work, such as driving a car or running a neural network.

- Every circle is a person who took part in DOSSA.
- A line joins two people who wrote a paper together; a thicker line means more joint papers.

Click a circle to see what the person did at DOSSA.
Type a name or a word of a title in the search box.

## A workshop with several hosts

DOSSA has its own organizers. It meets with MICRO, ISCA or HPCA, three conferences on computer architecture.

| Host | Conference | Years in this atlas |
|---|---|---|
| MICRO | The IEEE/ACM International Symposium on Microarchitecture | 2018, 2025, 2026 |
| ISCA | The International Symposium on Computer Architecture | 2019, 2023, 2024 |
| HPCA | The IEEE International Symposium on High-Performance Computer Architecture | 2021, 2022 |

## Where the data come from

- The programme comes from the pages of the workshop (https://prism.sejong.ac.kr/dossa-1/, https://prism.sejong.ac.kr/dossa-2/, https://prism.sejong.ac.kr/dossa-3/, https://prism.sejong.ac.kr/dossa-4/, https://prism.sejong.ac.kr/dossa-5/, https://prism.sejong.ac.kr/dossa-6/, https://prism.sejong.ac.kr/dossa-7/, https://prism.sejong.ac.kr/dossa-8/). Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- Every known edition is here.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, page |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
