# ✍️ CharRecogn

**Handwritten letter recognition in plain C.** A small neural network learns 32 handwritten letters,
including six accented Hungarian ones, from 512 tiny drawings. It needs no GPU and no framework, only
the [FANN](https://github.com/libfann/fann) library (Fast Artificial Neural Network).

```console
$ ./char_recogn pixmaps/a00.xpm
  XXXXXXX XX
 XX   XXXXXX
 X        XX
XX        XX
XX       XXX
XX       XXX
 XX     XXXX
 XX     XXXX   X
   X   XX XX   X
   XXXXX   XXX X
     XX     XXXX
              XX

OUTPUT (a):    1.00000000 ****
```

## How it works

```mermaid
flowchart LR
    I[16 × 16 pixel<br/>drawing] -->|256 inputs, 0 or 1| H[512 hidden<br/>neurons]
    H --> O[32 outputs,<br/>one per letter]
    O --> R[Highest value =<br/>recognised letter]
```

1. Each XPM picture becomes 256 numbers: white is 0, everything else is 1.
2. The training program picks a random picture, compares the answer with the right one, and adjusts the
   weights. It does this up to 1,000,000 times.
3. The network is saved to `char_recogn.net` after every 1,000 steps, so you can stop at any time and
   continue later.

## Build

```bash
sudo apt install build-essential libfann-dev
make CC="gcc -Wl,--no-as-needed"
```

The extra option is needed on Ubuntu and similar systems because the Makefile lists the libraries before
the object files. Without it, linking fails with `undefined reference to 'fann_…'`.

## Train and recognise

```bash
./char_recogn_train                # creates or continues char_recogn.net
./char_recogn pixmaps/k05.xpm      # recognises one picture
```

During training, the program shows the current picture, the answer and the mean squared error.

| Measured run | Value |
| --- | ---: |
| Training time | about 8 minutes on one PC |
| Training steps | about 585,000 steps |
| Mean squared error | 0.03% |
| Training pictures recognised | 512 of 512 pictures |

The last row shows that the network has learned its examples. It does not show how well it reads *new*
handwriting, because there is no separate test set. Making one is a good first experiment.

## The pictures

[`pixmaps/`](pixmaps) has 16 drawings of each of the 32 letters: `a`–`z` and `á é ó ö ú ü`.

| File name | Letter |
| --- | --- |
| `a00.xpm` … `a07.xpm`, `a10.xpm` … `a17.xpm` | a |
| `aa…`, `ee…`, `oo…`, `uu…` | á, é, ó, ú |
| `oe…`, `ue…` | ö, ü |

**Try your own handwriting:** draw a 16 × 16 pixel picture in GIMP with a white background, and export it
as XPM. The program expects one character per pixel and white as the first colour, as in the supplied files.

## Ideas for experiments

- Keep the drawings numbered `17` out of the training, and use them as a test set.
- Change the size of the hidden layer (`HIDDEN_NEURONS` in `char_recogn_train.c`). How small can it get?
- Try the other activation functions, which are ready in the source as comments.
- Shift the pictures by one pixel. Does the network still recognise them?

Delete `char_recogn.net` before training with a different network structure.

## License

[MIT](LICENSE)
