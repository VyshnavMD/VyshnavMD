![Vyshnav MD · Machine learning and distributed systems](assets/horizon.svg)

I like finding out how much I can build on the hardware I have. My latest experiment is **Grison**, a small language model trained on free GPUs and tested on a laptop with 6 GB of VRAM.

[![Grison · Small language models](assets/grison.svg)](https://github.com/VyshnavMD/Grison)

**Can a model learn to chat and still follow the facts in a passage?** I trained a 49M-parameter transformer from scratch and compared two ways of teaching it to answer instructions. You can explore the architecture on a CPU in a few cells.

[Source code](https://github.com/VyshnavMD/Grison) · [Run the notebook](https://colab.research.google.com/github/VyshnavMD/Grison/blob/main/Grison.ipynb) · [Read the experiment](https://github.com/VyshnavMD/Grison/blob/main/RESULTS.md)

[![EVE · Distributed AI workers](assets/eve.svg)](https://github.com/E-V-E-Engine/eve-system-master)

**What happens when a worker goes offline halfway through a job?** EVE coordinates AI tasks across machines. A PostgreSQL queue tracks jobs, and workers keep local receipts and checkpoints so they can recover interrupted work.

[Coordinator and dashboard](https://github.com/E-V-E-Engine/eve-system-master) · [Worker runtime](https://github.com/E-V-E-Engine/eve-system-worker)

[![BytLearn · NEET-UG study tools](assets/bytlearn.svg)](https://github.com/ByteLearn-Team/bytelearn-frontend)

**How do you connect a study question to the textbook?** BytLearn brings 79 chapters of biology, physics and chemistry into one study workspace. Its FastAPI backend retrieves relevant NCERT passages to ground answers.

[Study workspace](https://github.com/ByteLearn-Team/bytelearn-frontend) · [Retrieval API](https://github.com/ByteLearn-Team/bytelearn-backend)
