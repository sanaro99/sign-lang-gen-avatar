# GenSL demo page: a 3D signer in your browser

This repository shows a realistic 3D person signing in American Sign Language (ASL) on an ordinary web page. You can
make the person sign, change the face and hands, or play a demo clip.

It is the part of the GenSL project you can *see*. The listening, translating and checking happen in the other two
repositories.

> **This is a research prototype.** No Deaf signer has reviewed the signing yet, so please don't treat it as correct ASL.

<img src="docs/signing-demo.webp" width="520" alt="The 3D signer signing three short sentences: &quot;Hello, I am Deaf&quot;, &quot;I don't understand&quot; and &quot;Thank you&quot;. The written signs light up one by one below.">

*Recorded from the page in this repository. The gray and blue labels are the signs, in ASL order; blue is the one being
signed.*

## The big picture

GenSL listens to an online video and shows a 3D signer next to it. The colored boxes are the parts in **this** repository.

![Six steps from a video's speech to signing: listen, write it down, translate, check meaning, plan, sign. This repository covers the last step, the 3D signer, and the demo web page. The other steps are in the sign-lang-gen and signir repositories.](docs/how-it-fits.svg)

| Repository | What it does, in one line |
|---|---|
| [sign-lang-gen](https://github.com/sanaro99/sign-lang-gen) | The main project: hears the video, translates it, plans the signing and shows the signer |
| [signir](https://github.com/sanaro99/signir) | The fact-checker: makes sure the translation didn't change the meaning |
| **sign-lang-gen-avatar** (you are here) | The demo page: shows the same 3D signer in an ordinary browser tab |

**How they connect:** sign-lang-gen works out *what* to sign and *how*, after signir has checked the meaning. It sends
that plan to the 3D signer. The browser add-on uses its own copy of the signer, which lives in
[sign-lang-gen](https://github.com/sanaro99/sign-lang-gen/tree/main/gensl). The copy here is for demos.

## How it works

```mermaid
flowchart LR
    P["Signs to make, plus<br/>the face and the timing"] --> A["Signer page<br/>(avatar.html)"]
    M["3D character<br/>body, face, clothes, hair"] --> A
    A --> S["A person signing<br/>in your browser"]
```

The face matters as much as the hands. In ASL, raised eyebrows can turn a sentence into a yes/no question, and a
head-shake can mean "not". So the 3D signer moves the eyebrows, mouth and head as well as the hands.

## Try it

From this folder, run:

```bash
python3 -m http.server 8000
```

Then open one of these. Double-clicking the files won't work, because browsers block them from loading the 3D character.

| Open this | What you'll see |
|---|---|
| <http://localhost:8000/avatar.html> | The full signer. Try signs, faces, mouth shapes and hand shapes |
| <http://localhost:8000/example.html> | A simple first look, with a few sliders |
| <http://localhost:8000/driver-example.html> | The signer following a list of captions, as it would next to a video |
| <http://localhost:8000/demo/> | A spoken clip being signed. It needs your own sound clip, and either a saved run or the main project running. The steps are at the top of `demo/index.html` |

## What it can't do yet

- **On its own, it knows only 8 signs**, and they are rough, hand-made ones. The library of about 4,200 recorded signs
  belongs to the [main project](https://github.com/sanaro99/sign-lang-gen/tree/main/gensl/pipeline).
- **The lips don't fully close**, so some mouth shapes look slightly open.
- **Up close, bent knuckles** show small rough edges.

## Can we use this character?

Yes, including in a product, with limits. The character was made with Epic's MetaHuman Creator. It is free for anyone
with under $1 million a year in revenue, and **it must not be used to train or improve AI models**. Check
[Epic's license page](https://www.metahuman.com/license) again before any launch, because the terms can change.

## For developers

- [Controlling the signer from your own program](DRIVING.md)
- [How the 3D character is built, its quirks and how to rebuild it](docs/model-notes.md)
