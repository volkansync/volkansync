<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/still.webp">
  <img src="assets/cut.webp" width="100%" alt="A swordsman stands with his back to us, facing a sun too big for the frame. His first strike does nothing. The second leaves a crack. Small embers gather behind him, and the third strike splits the sun open. Night pours through the cut and the embers become its stars.">
</picture>

### Everything before this was a warm-up.

**Distributed intelligence. Local models. Rust.**

I hit the wall yesterday. It's still standing. So am I.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/panels-still.webp">
  <img src="assets/panels.webp" width="100%" alt="Three slanted panels. A breath, and the ember lights his face. A glint runs down the blade. A crack in the sun opens a little wider, with night behind it.">
</picture>

**Hit your limit?** Good. Now you know where to cut.

### Keep your golden one. Give me the small ones nobody picked.

| The sun says | I cut here |
|:--|:--|
| *"You need a data center."* | **8 GB of VRAM.** Quantize to 4-bit, keep what survives, measure what broke. |
| *"One giant model for everything."* | **Many small ones, each good at one thing.** Agents find each other by skill and talk directly, encrypted, machine to machine. If one goes dark, the next picks up. |
| *"Just send us your data."* | **It stops at the gate.** IDs, bank numbers and keys get masked before they leave the machine. Plain rules, so there's no model to sweet-talk. |
| *"Trust the answer."* | **Make it prove it.** A second small model checks the first one's work. If they disagree, it goes back. |

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/cuts-still.svg">
  <img src="assets/cuts.svg" width="100%" alt="The design in four cuts. Gate: a message passes a blade and the bank number in it comes out masked. Find: a request looks for a skill, skips an agent that is offline and reaches one that is awake. Work: a 16-bit model shrinks to 4-bit to fit your machine. Check: two answers that match pass, two that differ get cut.">
</picture>

**First strike:** the gate, in Rust. The rest is still a blueprint, and I'll call it that until it runs.

**On the whetstone:** `Rust` `iroh / QUIC` `llama.cpp` `4-bit GGUF` `local embeddings`

Then look at the sun again.
