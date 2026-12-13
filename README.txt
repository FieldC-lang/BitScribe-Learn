BitScribe in ARM 1.0.0
======================

A step-by-step course. You write BitScribe, a textbook writer, in ARMv7
assembly. It starts with "hello" and grows, one working version at a time,
into a BitNet b1.58 language model that loads and runs Microsoft's official
microsoft/bitnet-b1.58-2B-4T, made faster step by step with NEON until it
beats optimised C and Rust. The course has 18 units and 105 lessons.

It is built the way BitScribe in Rust is built: a shorter course, real
builds on Linux, a one-command final test of eight books, and an 11-check
bar for a sellable book. It is a separate release. It installs next to
BitScribe ARM Full Speed 3.0.0 and the other courses and does not replace
or touch them (its own package name, address, browser profile and saved
progress). On first start it brings over your Full Speed settings (look,
fonts, reading level); lesson progress starts fresh because the course is new.

Files in this folder
--------------------
BitScribe-in-ARM.html                 The whole course in one file. Open it in any modern browser.
BitScribe-in-ARM-1.0.0.apk            Android 5 to 14 (signed v1 and v2). Package app.bitscribe.inarm.course.
bitscribe-in-arm_1.0.0_amd64.deb      Debian, Ubuntu or Mint on 64-bit PCs. Real ARM builds live here.
bitscribe-in-arm-1.0.0-source.tar.gz  The course, the app, the launcher and the build scripts (see BUILD.txt inside).
SHA256SUMS.txt                        Checksums for the files above.
TEST-REPORT.txt                       What was tested before release, and what happened.
final-test-small-model/               What the finished BitScribe wrote here with its small model (see below).
COPYRIGHT.txt                         Third-party notices.

The Android signing key is not in this folder or in the source. It is kept
privately so that later versions can update this app.

Installing
----------
Browser: open BitScribe-in-ARM.html. Your progress is saved in that browser.
  Lessons run on the built-in ARM emulator. The Writer page writes books
  with the small model, right in the page.

Android: copy the .apk to the phone, open it, and allow "install unknown
  apps" for your file manager when Android asks. Lessons run on the
  built-in ARM emulator.

Linux:  sudo apt install ./bitscribe-in-arm_1.0.0_amd64.deb
  Then open "BitScribe in ARM" from the app menu, or run bitscribe-in-arm.

Real ARM builds (Linux)
-----------------------
With the GNU ARM tools installed, every lesson is also assembled, linked
and run for real, on top of the emulator run. A lesson passes only when
both runs pass. On a PC the ARM program runs through qemu-arm; on a 32-bit
ARM Linux computer it runs directly.

  sudo apt install gcc-arm-linux-gnueabihf binutils-arm-linux-gnueabihf libc6-dev-armhf-cross qemu-user-static

  bitscribe-in-arm --check-tools     says whether real builds work here

The Profile page shows the same. Without the tools, lessons still run on
the emulator, and the app says so. On the Writer page you can choose to
run your own BitScribe for real; books are saved in ~/BitScribe/books, and
official models go in ~/BitScribe/models/<name>/.

The official model (on your own computer)
-----------------------------------------
The weights could not be downloaded where this course was built, so this
step is yours. Unit 18, lesson "Write sellable books with the official
BitNet", walks through it. In short:

  1. Open https://huggingface.co/microsoft/bitnet-b1.58-2B-4T/tree/main
  2. Download config.json, model.safetensors (about 1.2 GB) and tokenizer.json.
  3. Put the three files in a folder ~/BitScribe/models/bitnet-2b4t
     (make the folders if they are not there).

  Or in a terminal:
    mkdir -p ~/BitScribe/models/bitnet-2b4t && cd ~/BitScribe/models/bitnet-2b4t
    for f in config.json tokenizer.json model.safetensors; do
      curl -L -O https://huggingface.co/microsoft/bitnet-b1.58-2B-4T/resolve/main/$f
    done

Check the sizes against the model page, and read its licence before you
sell books (it was MIT when this was written). You need about 3 GB of free
disk space and 4 GB of memory or more.

Check that it loads (it prints "model: 30 layers, 2560 dims" near the start):

  bitscribe-in-arm --model bitnet-2b4t --topic "Volcanoes" --pages 2

The final test: one command
---------------------------
  bitscribe-in-arm --final-test --model bitnet-2b4t

It writes a 10-page book on each of 8 very different topics (volcanoes,
the Roman Empire, photosynthesis, Pythagoras' theorem, how the Internet
works, personal finance for teenagers, the history of jazz, baking bread),
checks each one, and prints a summary of which pass. Everything goes to
~/BitScribe/final-tests/<date>/final-test/, with summary.txt, one quality
report per book, and the PDF, EPUB and Markdown of each book. Leave out
--offline so it can research on Wikipedia (it needs curl). --pages N and
--books N change the size of the run.

The command runs the course's finished BitScribe built for your computer,
so it is quick. Your own assembly version runs the same test from the
course's last lessons, or on a Raspberry Pi from "Export project".

The 11 checks each book must pass: at least 3 learning objectives, a
worked example and 5 exercises with answers in every chapter; the model's
own explanation in every chapter; at least half the text in the book's own
words; 80% of the model's sections passing the fact and voice checks;
reading level within 2 grades of the one asked for; a glossary of 10 terms
or more; every source in the reference list; an index of 20 terms or more;
and at least 80% of the pages asked for. A book that passes all 11 is then
read by a person before it is sold.

What the small model managed here
---------------------------------
final-test-small-model/summary.txt is an honest run of the same test with
the small model you train in the course, offline, with only the sample
articles. All 8 books were marked NOT READY, as the course says they will
be: the small model's sections rarely pass the checks and the index stays
short. The structure, contents page, exercises, glossary, PDF and EPUB all
work. Sellable quality needs the official 2B4T model, which has not been
run here, so whether it reaches 8 of 8 is what your own final test will
show.

Other commands
--------------
  bitscribe-in-arm train --text my_notes.txt --steps 2000 --out mine
      trains a small BitNet; it is saved in ~/BitScribe/models/mine
  bitscribe-in-arm --help
