# Netherlands Amsterdam Software Companies CLI

Open source MIT Python CLI and 50 row zero PII CSV sample from the live SpecStream `nl-bedrijven-lists` catalog, covering **89 verified records** in the full dataset.

* **Full downloadable CSV dataset (89 rows, $15 to $99 instant export):** [https://specstream.ai/data/nl-bedrijven-lists/software-development-companies-in-amsterdam](https://specstream.ai/data/nl-bedrijven-lists/software-development-companies-in-amsterdam)
* **Browse all nl bedrijven lists datasets:** [https://specstream.ai/data/nl-bedrijven-lists](https://specstream.ai/data/nl-bedrijven-lists)
* **Live API and MCP server ($2 free credit, no card required):** [https://specstream.ai/app](https://specstream.ai/app)

## Usage

```bash
python3 cli.py --limit 10
python3 cli.py --search tech --json
SPECSTREAM_API_KEY=your_key python3 cli.py --live-query "Netherlands Amsterdam Software Companies CLI" --limit 5
```

## Schema

| Column | Description |
| --- | --- |
| `Bedrijfsnaam` | Structured field from the live SpecStream nl bedrijven lists dataset |
| `Categorie` | Structured field from the live SpecStream nl bedrijven lists dataset |
| `Stad` | Structured field from the live SpecStream nl bedrijven lists dataset |
| `Provincie` | Structured field from the live SpecStream nl bedrijven lists dataset |
| `Website` | Structured field from the live SpecStream nl bedrijven lists dataset |
| `Status` | Structured field from the live SpecStream nl bedrijven lists dataset |
| `Betrouwbaarheid` | Structured field from the live SpecStream nl bedrijven lists dataset |
| `Source` | Structured field from the live SpecStream nl bedrijven lists dataset |

## License

* CLI code: MIT License
* 50 row open sample CSV: CC BY 4.0 (attribution to SpecStream at https://specstream.ai/data/nl-bedrijven-lists)
