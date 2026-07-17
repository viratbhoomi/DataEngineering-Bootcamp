# Month 1 - Day 1
# Linux Basics for Data Engineering

---

# Objective

Learn the fundamental Linux commands used by Data Engineers to inspect, validate, search, count, and manipulate files before processing them with Python, Spark, SQL, or Airflow.

---

# Commands Covered

- cat
- head
- tail
- grep
- wc
- cut
- Pipes (|)
- Output Redirection (>)
- Append Redirection (>>)

---

# 1. cat

## Purpose

Displays the entire contents of a file.

The word **cat** stands for **concatenate**.

Originally it was designed to join multiple files together.

### Syntax

```bash
cat filename
```

### Example

```bash
cat data/employees.csv
```

### Output

```text
id,name,department,salary
1,Alice,IT,75000
2,Bob,HR,55000
3,Charlie,IT,82000
4,David,Finance,68000
5,Eva,Marketing,60000
```

### Multiple Files

```bash
cat file1 file2
```

### Merge Files

```bash
cat file1 file2 > merged.txt
```

---

# 2. head

## Purpose

Displays the beginning of a file.

Default:

Shows first 10 lines.

### Syntax

```bash
head filename
```

### Show first 3 lines

```bash
head -3 data/employees.csv
```

### Show only header

```bash
head -1 data/employees.csv
```

---

# 3. tail

## Purpose

Displays the end of a file.

Default:

Shows last 10 lines.

### Syntax

```bash
tail filename
```

### Last employee

```bash
tail -1 data/employees.csv
```

### Last two employees

```bash
tail -2 data/employees.csv
```

---

## Special Syntax

```bash
tail -n +2 data/employees.csv
```

This DOES NOT mean

"Last two lines"

Instead it means

"Start reading from line 2 until the end."

Used for skipping CSV headers.

---

# 4. grep

## Purpose

Searches for matching text.

### Syntax

```bash
grep pattern filename
```

### Example

```bash
grep IT data/employees.csv
```

### Count matches

```bash
grep -c IT data/employees.csv
```

### Show line numbers

```bash
grep -n IT data/employees.csv
```

### Ignore case

```bash
grep -i laptop data/sales.csv
```

---

# 5. wc

## Purpose

Counts

- Lines
- Words
- Bytes

### Count lines

```bash
wc -l data/employees.csv
```

### Count words

```bash
wc -w data/employees.csv
```

### Count bytes

```bash
wc -c data/employees.csv
```

---

# Count Employees Only

```bash
tail -n +2 data/employees.csv | wc -l
```

Process

employees.csv

↓

Remove header

↓

Count remaining lines

---

# 6. cut

## Purpose

Extract specific columns from a file.

### Syntax

```bash
cut -d',' -f2 filename
```

### Options

-d

Delimiter

-f

Field

---

### Employee Names

```bash
cut -d',' -f2 data/employees.csv
```

### Departments

```bash
cut -d',' -f3 data/employees.csv
```

### Salaries

```bash
cut -d',' -f4 data/employees.csv
```

### Multiple Fields

```bash
cut -d',' -f2,4 data/employees.csv
```

### Field Range

```bash
cut -d',' -f2-4 data/employees.csv
```

---

# Combining tail and cut

Skip header

↓

Extract names

```bash
tail -n +2 data/employees.csv | cut -d',' -f2
```

Output

```text
Alice
Bob
Charlie
David
Eva
```

---

# Pipes

Symbol

```bash
|
```

Purpose

Pass the output of one command to another command.

Example

```bash
tail -n +2 data/employees.csv | wc -l
```

Process

CSV

↓

tail

↓

wc

↓

Result

---

Another Example

```bash
tail -n +2 data/employees.csv | cut -d',' -f2
```

---

# Output Redirection

Overwrite file

```bash
>
```

Example

```bash
grep IT data/employees.csv > output/it.csv
```

Creates

output/it.csv

---

# Append

```bash
>>
```

Example

```bash
grep HR data/employees.csv >> output/it.csv
```

Adds new data to the existing file.

---

# Difference Between > and >>

>

Overwrites the file.

>>

Appends to the existing file.

---

# Here Document (Heredoc)

A heredoc provides multiple lines of input to a command.

Example

```bash
cat > data/test.txt << EOF
Linux
Git
SQL
Python
EOF
```

EOF is simply a marker.

It could also be

```bash
<< END
```

or

```bash
<< STOP
```

The opening and closing marker must match.

---

# Important Options Learned

head

-1

Show first line

tail

-1

Show last line

tail

-n +2

Start from line 2

grep

-c

Count matches

grep

-n

Show line numbers

grep

-i

Ignore case

cut

-d

Delimiter

cut

-f

Field

wc

-l

Count lines

wc

-w

Count words

wc

-c

Count bytes

---

# Common Mistakes

## Forgetting delimiter

Wrong

```bash
cut -f2 employees.csv
```

Correct

```bash
cut -d',' -f2 employees.csv
```

---

## Forgetting file path

Wrong

```bash
grep IT employees.csv
```

Correct

```bash
grep IT data/employees.csv
```

---

## Using >

instead of >>

When appending.

---

## Forgetting

tail -n +2

before counting CSV records.

---

# Real Data Engineering Usage

Before loading a CSV into Spark

Check columns

```bash
head file.csv
```

Check last records

```bash
tail file.csv
```

Count records

```bash
tail -n +2 file.csv | wc -l
```

Find errors

```bash
grep ERROR app.log
```

Extract required columns

```bash
cut -d',' -f1,3 customer.csv
```

---

# Interview Questions

## What is cat?

Displays or concatenates files.

---

## Difference between head and tail?

head shows beginning.

tail shows end.

---

## What does

tail -n +2

do?

Starts displaying from line 2 until the end.

---

## Difference between > and >> ?

>

Overwrite

>>

Append

---

## What is grep?

Search utility.

---

## What does grep -c do?

Counts matches.

---

## What does grep -n do?

Shows line numbers.

---

## What does wc do?

Counts lines, words and bytes.

---

## What is cut?

Extracts selected fields from a file.

---

## What does -d mean?

Delimiter.

---

## What does -f mean?

Field.

---

# Key Takeaways

✓ Linux commands can be combined using pipes.

✓ CSV headers are commonly skipped using

tail -n +2

✓ cut extracts required columns.

✓ grep filters rows.

✓ wc counts data.

✓ Output can be redirected into new files.

✓ These commands form the first stage of many ETL pipelines.

---

# Commands Mastered

✅ cat

✅ head

✅ tail

✅ grep

✅ wc

✅ cut

✅ |

✅ >

✅ >>

✅ Heredoc (<< EOF)

---

# Next Topic

Linux Sorting

- sort
- Numeric sorting
- Reverse sorting
- Sorting CSV columns
- Combining sort with grep, cut, and tail
