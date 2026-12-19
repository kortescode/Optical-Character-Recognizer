# Optical Character Recognizer

![Java](https://img.shields.io/badge/language-Java-orange)
![FANN](https://img.shields.io/badge/neural%20network-FANN-blue)
![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue)

Optical Character Recognizer is a Java desktop application that converts handwritten characters into machine-encoded text. It segments an image into individual characters and classifies each one with a multilayer artificial neural network built on the [FANN](https://github.com/libfann/fann) library.

<p align="center">
  <img src="img/previews/text_preview.png" width="500" alt="Handwritten French sentence with each detected character outlined in red, recognised as text with its reliability score">
</p>

## Features

- **Two input modes**: open a BMP image from disk, or draw characters with the mouse on a built-in canvas.
- **Multi-character and multi-line recognition**: every character in the image is detected, located and read in order, so whole words and sentences can be recognised.
- **95 character classes**: upper-case and lower-case letters, digits and the printable ASCII symbols (`` & ' @ ` \ ^ : , $ = ! > - { ( [ < # % | + . ? " } ) ] ; / * ~ _ ``).
- **Visual feedback**: the detected characters are outlined in red on the displayed image.
- **Reliability score**: each result comes with a confidence percentage derived from the network's outputs.
- **Sample dataset included**: about 380 handwritten BMP samples to try the recognizer on, plus the training data and trained networks.

## How it works

1. **Input.** The image comes either from a `.bmp` file (Browse) or from a 750 x 450 drawing canvas (Draw).
2. **Segmentation** ([`Characters.java`](src/bmp/Characters.java)). The image is scanned row by row. Each dark pixel that is not already inside a known character starts a bounding box, which is grown repeatedly until it contains the whole glyph. Characters are placed on a coarse grid (one cell per 10 x 10 pixels) according to their position, and grid rows close to each other are merged into a single text line.
3. **Normalisation** ([`Character.java`](src/bmp/Character.java)). Each character is cropped, resized to 16 x 16 pixels and thresholded to pure black and white, giving a 256-value input vector.
4. **Classification** ([`NeuralNetwork.java`](src/fann/NeuralNetwork.java)). The vector is fed to a trained FANN network (256 inputs, 80 hidden neurons, 95 outputs) through the fannj Java binding. The output neuron with the highest activation gives the character.
5. **Text assembly.** Empty grid cells produce blanks: long runs of blanks become a single space between words, shorter ones are dropped. The reliability shown is the average activation of the winning output neurons, as a percentage.

The `dat/` folder holds FANN training data (`ocr-train.dat`, `ocr-test.dat`) that [`Dat.java`](src/fann/Dat.java) generates from the sample images, and `net/` holds three saved FANN networks. The training step itself is not part of this repository. The application loads `net/ocr3.net` at startup.

## Requirements

- **JDK 8** with `javac` and `jar` (the project was built with OpenJDK 8)
- **GNU Make**
- **FANN**, the Fast Artificial Neural Network native library. On Debian or Ubuntu:
  ```bash
  sudo apt-get install libfann-dev
  ```
  The repository also ships `lib/fannfloat.dll`, a 32-bit Windows build of FANN.
- **A graphical desktop**: the interface uses Swing. On Linux this means an X server, for example:
  ```bash
  sudo apt-get install xorg
  ```

The Java dependencies (fannj, JNA) are bundled in [`lib/`](lib/).

## Build

```bash
make
```

This compiles the sources and packages them into `OCR.jar`. Other targets:

| Target        | Action                                  |
| ------------- | --------------------------------------- |
| `make all`    | Same as `make`                          |
| `make clean`  | Remove the compiled `.class` files      |
| `make fclean` | Remove the `.class` files and `OCR.jar` |
| `make re`     | Rebuild from scratch                    |

## Usage

Start the application from the repository root (the `net/` and `dat/` folders are resolved from the working directory):

```bash
make run
```

which runs `java -Djna.library.path=./lib/ -jar OCR.jar`.

Then:

1. Click **Browse** to open a `.bmp` file, or **Draw** to write characters with the mouse and click **Done**.
2. Click **Compute**. The recognised text, the reliability and the image with the detected characters appear in the window.

<p align="center">
  <img src="img/previews/browse_preview.png" width="250" alt="File chooser opened on the img/letters sample folder">
  <img src="img/previews/draw_preview.png" width="250" alt="Drawing canvas with the words Victoria peak written by hand">
</p>

### Sample images

| Folder                                       | Content                                         | File name pattern                     |
| -------------------------------------------- | ----------------------------------------------- | ------------------------------------- |
| [`img/letters/`](img/letters/)               | Upper-case letters, four samples per letter      | `a-1.bmp` (reads as `A`)              |
| [`img/letters_small/`](img/letters_small/)   | Lower-case letters, four samples per letter      | `a_small-1.bmp`                       |
| [`img/numbers/`](img/numbers/)               | Digits 0 to 9, four samples per digit            | `num_0-1.bmp`                         |
| [`img/symbols/`](img/symbols/)               | Punctuation and symbols                          | `sym_arob-1.bmp` (`@`)                |
| [`img/texts/`](img/texts/)                   | A full handwritten sentence on several lines     | `example.bmp`                         |

For example, `img/letters/w-2.bmp`, `img/symbols/sym_arob-2.bmp` and `img/texts/example.bmp` give the results shown in the screenshots:

<p align="center">
  <img src="img/previews/letter_preview.png" width="250" alt="Recognition of a handwritten W from img/letters/w-2.bmp">
  <img src="img/previews/symbol_preview.png" width="250" alt="Recognition of a handwritten @ symbol from img/symbols/sym_arob-2.bmp">
</p>

### Tuning

| Setting                                  | Constant               | File                                                                 |
| ---------------------------------------- | ---------------------- | -------------------------------------------------------------------- |
| Drawing pen size (pixels)                | `DRAWINGSTROKE`        | [`Ocr.java`](src/main/Ocr.java)                                      |
| Drawing canvas width                     | `DRAWINGIMGWIDTH`      | [`Ocr.java`](src/main/Ocr.java)                                      |
| Drawing canvas height                    | `DRAWINGIMGHEIGHT`     | [`Ocr.java`](src/main/Ocr.java)                                      |
| Vertical line-merging sensitivity        | `MATRIX_SPACE_SENSI_Y` | [`ICharactersConstants.java`](src/bmp/ICharactersConstants.java)     |
| Horizontal word-space sensitivity        | `MIN_SPACE_CHARS`      | [`INeuralNetworkConstants.java`](src/fann/INeuralNetworkConstants.java) |
| Network file loaded at startup           | `NET_FILE`             | [`INeuralNetworkConstants.java`](src/fann/INeuralNetworkConstants.java) |

## Project structure

```
.
├── src/
│   ├── main/    Entry point, application setup and main window logic (Browse, Draw, Compute)
│   ├── bmp/     Image loading, character segmentation and 16 x 16 normalisation
│   ├── fann/    FANN network wrapper, character set and training-data generator
│   ├── gui/     Swing components (window, panels, buttons, labels, text field)
│   └── util/    Small helpers
├── net/         Trained FANN networks (ocr1.net, ocr2.net, ocr3.net)
├── dat/         FANN training and test data generated from the samples
├── img/         Handwritten samples and screenshots
├── lib/         fannj, JNA and image4j jars, Windows FANN library
├── Makefile
└── MANIFEST.MF
```

## License

Distributed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0). See [`LICENSE`](LICENSE) for more information.
