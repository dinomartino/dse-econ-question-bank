# DSE Economics question bank

Past paper questions for Hong Kong DSE Economics, as data files: 1,774 multiple-choice questions in 72 topics and 581 long questions in 50 topics, and 7 whole data-response questions, from HKCEE, HKALE and HKDSE papers, each in English and Chinese with its official answer or marking scheme.

## Files

- `manifest.json`: the list of topics (title, number of questions, file, size, checksum) and a
  search index with the plain words of every question.
- `topics/<topic>.json`: the questions of one topic, oldest paper first. A passage shared by
  several questions stands above them. Diagrams are inside the file.
- `lq/<topic>.json`: the long questions of one topic (a whole question, or the parts of it in that topic), oldest paper first, each part with its marking scheme. `manifest.json`'s `lq` block lists these files and their search index. A question appears only where the examination authority published its marking scheme in both languages.
- `lq/whole/<question>.json`: one whole data-response question (HKDSE 2019 to 2025), with all its sources and parts. `manifest.json`'s `lq.whole` block lists these files.

The files are read by a worksheet editor for teachers, which shows them as a read-only bank
to pick questions from. Base address for reading them:

    https://raw.githubusercontent.com/dinomartino/dse-econ-question-bank/main/

## What is not here

No explanations, no marking notes, no student data. Questions whose English and Chinese
versions are not yet matched are left out until they are.

## Copyright

The examination questions remain the copyright of their examination authority. This
repository grants no licence to them.
