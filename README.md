# project2txt

Concatenates any project (local folder or GitHub repo) into a single text file, ready for AI consumption.

## Install

```bash
npm i -g project2txt        # global install (run anywhere)
# or
npx project2txt <args>      # no install required
```

## Usage

```bash
project2txt <path_or_repo> [flags]
```

## Флаги

- `--out NAME` — output file name (default: project.txt)
- `--dir FOLDER` — output folder (default: output)
- `--maxMb N` — max total size in MB (default: 5)
- `--maxLines N` — max lines per chunk; 0 = unlimited
- `--keep` — keep temporary clone folder (GitHub mode only)

## Examples

```bash
# local project
project2txt ./myProject --out bundle.txt --maxLines 5000

# short repo syntax
project2txt facebook/react --dir scans --name react.txt

# full URL
project2txt https://github.com/vercel/next.js --dir output --name next.txt --maxMb 10

# keep clone folder
project2txt user/repo --keep
```

## What it does



- Clones the repo if a GitHub URL is provided.
- Ignores:  
  `.git`, `node_modules`, `dist`, `build`, `*.log`, `*.yaml`,  
  `readme*`, `eslint.config.js`, `manifest.json`.
- Collects:  
  `ts`, `tsx`, `js`, `jsx`, `css`, `scss`, `sass`, `less`, `json`, `html`, `md`.
- Splits output only at file boundaries  
  (`----- file: … -----`).
- If a single file exceeds `maxLines`, it is split into `part-N` pieces.
- Saves the result to the specified label; on subsequent runs, `-N` is appended to the name.

## License

MIT License  
© da-b1rmuda  
Web2Bizz
