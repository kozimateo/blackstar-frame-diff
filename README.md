# Black Star · Frame Diff

Compare grayscale frames and measure the region that changed between them.

![Running Black Star · Frame Diff interface](docs/interface.webp)

## Run locally

Use Python 3.12. Only the Python standard library is needed.

```sh
python run.py
```

Open [127.0.0.1:8090](http://127.0.0.1:8090/). Stop the server with Ctrl+C before starting another tool on this port. Keep the server on loopback.

## Using Frame Diff

Adjust the pixel threshold and advance the sample. To use your own data, import `frameDiff` from `public/index.mjs` and pass two equal-length grayscale `Uint8Array` buffers, width, height and threshold.

## Data and limitations

The interactive study uses generated samples. The exported function supports up to 1,048,576 pixels per frame and returns the count, fraction and bounding box.

## Browser check

Advance the sample and verify that the measurement changes. To run the included check, install the test dependencies in a clean environment after the steps above and stop the app first.

```sh
python -m pip install playwright
python -m playwright install chromium
python test_browser.py
```

[Black Star suite](https://github.com/kozimateo/blackstar) · [AGPL-3.0](LICENSE)
