BitScribe in Java 1.0.0
=======================

A step-by-step course. You write BitScribe, a textbook writer, in Java. It
starts with "hello" and grows, one lesson at a time, into a full BitNet b1.58
language model that loads and runs Microsoft's official
microsoft/bitnet-b1.58-2B-4T. The course has 18 units and 105 lessons, mostly
following BitScribe in Rust. Every lesson's solution was compiled with real
javac and run with real java before release.

This is a separate release. It installs next to the Rust and ARM courses and
does not replace them.

Files in this folder
--------------------
BitScribe-in-Java.html             The whole course in one file. Open it in any modern browser.
BitScribe-in-Java-1.0.0.apk        Android 5 to 14 (signed v1 and v2). Package app.bitscribe.javagrow.
bitscribe-java_1.0.0_all.deb       Debian, Ubuntu or Mint (any PC; needs Java 17 or newer).
bitscribe-java-1.0.0-source.tar.gz The course text, the app, the helper and the build scripts.
SHA256SUMS.txt                     Checksums for the four files above.
TEST-REPORT.txt                    What was tested, and how.
final-test-small-model/            What the finished BitScribe wrote here with its small model (see below).

The Android signing key is not in this folder or in the source archive. It is
kept privately with the project, so later versions can update the app.

Installing
----------
Browser: open BitScribe-in-Java.html. Your progress is saved in that browser.
  Lessons show the output recorded with real Java. The Writer tab writes books
  with the small model, right in the page (the finished BitScribe, compiled
  from Java to JavaScript).

Android: copy the .apk to the phone, open it, and allow "install unknown apps"
  for your file manager when Android asks.

Linux:  sudo apt install ./bitscribe-java_1.0.0_all.deb
  Then open "BitScribe in Java" from the app menu, or run bitscribe-java.
  If a Java compiler is installed (sudo apt install openjdk-17-jdk-headless,
  or any JDK 17 or newer), every lesson compiles and runs your own code for
  real with javac and java, and a lesson only passes when its run (or its
  tests) pass. The Writer can then use web research, books of up to 600 pages
  and 10 volumes, and the official model. Books are saved in ~/BitScribe/books.
  Official models go in ~/BitScribe/models/<name>/ (the folder holds
  config.json and model.safetensors).

The official model and the final test (on your own computer)
------------------------------------------------------------
The weights cannot be downloaded in the place this course was built, so the
last step is yours. Unit 17, lesson "Downloading the real model and the final
test", walks through it. In short:

  mkdir -p ~/BitScribe/models/bitnet-2b4t && cd ~/BitScribe/models/bitnet-2b4t
  for f in config.json generation_config.json tokenizer.json tokenizer_config.json model.safetensors; do
    curl -L -O https://huggingface.co/microsoft/bitnet-b1.58-2B-4T/resolve/main/$f
  done

model.safetensors is about 1.19 GB. Check the sizes against the model page,
and read its licence before you sell books (it was MIT when this was written).

Then run the final test with one command, the proof of whether the finished
BitScribe writes sellable books on any topic:

  mkdir -p ~/BitScribe/final && cd ~/BitScribe/final && java -Xss64m -Xmx4g -cp /usr/lib/bitscribe-java/bitscribe-java.jar BitScribe --model ~/BitScribe/models/bitnet-2b4t --final-test --pages 40

(That is the .deb's copy of BitScribe 1.0. With your own course code, compile
it with  javac -d classes BitScribe.java  and use  -cp classes  instead.)
Leave out --offline so it can research on Wikipedia. Add
--sources NOTES-FOLDER TOPIC to test an eighth book from your own notes. It
prints which books pass, and writes final-test/summary.txt and one quality
report per book. Java runs the 2B model at roughly 2 tokens (about 1.5 words) a second on a
4-core PC, so 8 books of 40 pages take many hours: try --pages 10 first.

The bar each book must pass (the 11 checks): at least 3 learning objectives,
a worked example and 5 exercises with answers in every chapter, the model's
own explanation in every chapter, at least half the text in the book's own
words, 80% of the model's paragraphs passing the fact and voice checks,
reading level within 2 grades of the one asked for, a glossary of 10 terms or
more, every source in the reference list, an index of 20 terms or more, and
at least 80% of the pages asked for. A book that passes all 11 is then read
by a person before it is sold.

What the small model managed here
---------------------------------
final-test-small-model/summary.txt is an honest run of the same test with the
small model you train in the course, offline, with only the 24 sample
articles, on 8 topics (7 built in, plus one from the sample bee notes). Every
book was marked NOT READY, as the course says it will be: the small model's
paragraphs never pass the checks, so the books are only quoted source text.
Topics that are not among the 24 articles come out almost empty offline. The
structure, contents page, PDF and EPUB all work. Sellable quality needs the
official model and web research, which only your own computer can provide,
and it has not been tested here.

Credits and licences: see COPYRIGHT.txt.
