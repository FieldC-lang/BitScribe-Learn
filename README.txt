BitScribe in Rust 1.0.0
=======================

A step-by-step course. You write BitScribe, a textbook writer, in Rust. It
starts with "hello" and grows, one lesson at a time, into a full BitNet b1.58
language model that loads and runs Microsoft's official
microsoft/bitnet-b1.58-2B-4T. The course has 18 units and 105 lessons. Every
lesson's solution was compiled and run with real rustc before release.

This is a separate release from the BitScribe ARM courses. It installs next
to them and does not replace them.

Files in this folder
--------------------
BitScribe-in-Rust.html             The whole course in one file. Open it in any modern browser.
BitScribe-in-Rust-1.0.0.apk        Android 5 to 14 (signed v1 and v2). Package app.bitscribe.rustgrow.
bitscribe-rust_1.0.0_amd64.deb     Debian, Ubuntu or Mint on 64-bit PCs.
bitscribe-rust-1.0.0-source.tar.gz The course text, the app, the helper and the build scripts.
SHA256SUMS.txt                     Checksums for the three apps.
final-test-small-model/            What the finished BitScribe wrote here with its small model (see below).
signing/                           The Android signing key. Keep it private (see signing/README.txt).

Installing
----------
Browser: open BitScribe-in-Rust.html. Your progress is saved in that browser.
  Lessons show recorded output. The Writer tab writes books with the small
  model, right in the page.

Android: copy the .apk to the phone, open it, and allow "install unknown apps"
  for your file manager when Android asks.

Linux:  sudo apt install ./bitscribe-rust_1.0.0_amd64.deb
  Then open "BitScribe in Rust" from the app menu, or run bitscribe-rust.
  If rustc is installed (sudo apt install rustc, or rustup), every lesson
  compiles and runs your own code for real. The Writer can then use web
  research, books of up to 600 pages and 10 volumes, and the official model.
  Books are saved in ~/BitScribe/books. Official models go in
  ~/BitScribe/models/<name>/ (the folder holds config.json and model.safetensors).

The official model (on your own computer)
-----------------------------------------
The weights cannot be downloaded in the place this course was built, so the
last step is yours. Unit 17, lesson "Downloading the real model and the final test", walks
through it. In short:

  mkdir -p ~/BitScribe/models/bitnet-2b4t && cd ~/BitScribe/models/bitnet-2b4t
  for f in config.json generation_config.json tokenizer.json tokenizer_config.json model.safetensors; do
    curl -L -O https://huggingface.co/microsoft/bitnet-b1.58-2B-4T/resolve/main/$f
  done

model.safetensors is about 1.19 GB. Check the sizes against the model page,
and read its licence before you sell books (it was MIT when this was written).

Then run the final test, the proof that the finished BitScribe writes
sellable books on any topic:

  bitscribe --model ~/BitScribe/models/bitnet-2b4t --final-test --pages 40

(After installing the .deb the program is /usr/lib/bitscribe-rust/bitscribe;
if you built your own with cargo it is ./target/release/bitscribe.) Leave
out --offline so it can research on Wikipedia. Add --sources NOTES-FOLDER to
test an eighth book from your own notes. Results go to final-test/summary.txt,
one quality report per book. The bar each book must pass: at least 3 learning
objectives, a worked example and 5 exercises with answers in every chapter,
the model's own explanation in every chapter, at least half the text in the
book's own words, 80% of the model's paragraphs passing the fact and voice
checks, reading level within 2 grades of the one asked for, a glossary of 10
terms or more, every source in the reference list, an index of 20 terms or
more, and at least 80% of the pages asked for. A book that passes all 11 is
then read by a person before it is sold.

What the small model managed here
---------------------------------
final-test-small-model/summary.txt is an honest run of the same test with the
small model you train in the course, offline, with only the 24 sample
articles. All 8 books were marked NOT READY, as the course says they will be:
the small model's paragraphs never pass the checks, so the books are only
quoted source text. Topics that are not among the 24 articles (Pythagoras,
personal finance, jazz) come out almost empty offline. The structure,
contents page, exercises, PDF and EPUB all work. Sellable quality needs the
official model and web research, which only your own computer can provide.

Credits and licences: see COPYRIGHT.txt.
