# NiCadJimple

Extends [NiCad](https://www.txl.ca/txl-nicaddownload.html) with [Jimple](https://github.com/soot-oss/soot) support for code-clone detection on Java bytecode level, evaluated against [BigCloneBench](https://github.com/StoneDetector/Stubber) using [BigCloneEval](https://github.com/jeffsvajlenko/BigCloneEval).

---

## Requirements

- [`TXL` and Turing+ Compiler](https://www.txl.ca/txl-index.html)
- `java-1.8.0-openjdk-amd64`

---

## Usage

### 1. Prepare Test Files

Get a fresh copy of BigCloneBench files and `H2.db` from the [stubbed version](https://github.com/StoneDetector/Stubber):

- Place the Java files (including subfolders) into the `Testfiles/` folder
- Place the database into `BigCloneEval/bigclonebenchdb/`

---

### 2. Create the Mapper

Run the mapper to convert Java files to Jimple:

```bash
./create_mapper Testfiles
```

> ⚠️ This **replaces** all `.java` and `.jar` files in `Testfiles/` with their Jimple equivalents.
> Create a backup first if you still need the originals.

This generates `mapper.csv`. Afterwards, move all folders (or files if no folders exist) into:
```
BigCloneEval/ijadataset/bcb_reduced/
```

#### For large datasets (100MB+)

Run the three steps separately instead:

```bash
./create_mapper_first Testfiles    # → mapper_java.csv  (all function names)
./create_mapper_second Testfiles   # → generates Jimple files
./create_mapper_third Testfiles    # → mapper.csv
```

---

### 3. Set Up BigCloneEval (BCE)

```bash
# In the BigCloneEval/ directory:
make

cd commands/
./init
./registerTool -n "NiCad" -d "Default Configuration"
```

> ⚠️ The path to NiCad is **hardcoded** in `sample/nicadRunner` — update it to match your local path.

```bash
./clearClones -t1
./detectClones -m=5000 -o=../output/output_bce.csv -r ../sample/nicadRunner
```

This produces `output/output_bce.csv`.

---

### 4. Map & Evaluate Results

Move `output_bce.csv` into `NiCadJimple/output/`, then run:

```bash
# In NiCadJimple/
./create_clones.sh
```

```bash
# In BigCloneEval/commands/
./importClones -t1 -c output.csv
./evaluateTool -t=1 --output="report" --mil=15
```

This generates the final **clone detection report**.
