# float-screensaver-data

The manifest consumed by [Float](https://github.com/Jameswlepage/float-screensaver),
a Google TV screensaver. Public so the TV can fetch it without credentials —
pushing here is the deployment.

`butdoesitfloat.json` — 1,040 posts indexed from
[but does it float](https://butdoesitfloat.com), an archive that last published
in May 2017.

Each entry carries an artist credit, the post's epigraph, and for every image a
URL plus its native dimensions. **No artwork is copied or redistributed here.**
The images are referenced at their original location and streamed from the
source CDN at display time; dimensions are recorded so the layout engine can
compose a frame without downloading anything first.

    { "site": "bdif",
      "title":  "Only the great generalizations survive",
      "artist": "Robert Canali",
      "note":   "Only the great generalizations survive",
      "url":    "https://butdoesitfloat.com/...",
      "images": [ { "url": "https://freight.cargo.site/...",
                    "w": 1016, "h": 700, "a": 1.4514 } ] }
