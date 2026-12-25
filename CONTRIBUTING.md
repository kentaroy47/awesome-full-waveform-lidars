# Contributing to Awesome Full-Waveform LiDARs

Contributions are warmly welcomed! If you know of a paper, dataset, simulator, or open-source toolkit related to **Full-Waveform LiDAR**, **Transient Imaging**, **Single-Photon (SPAD) LiDAR**, or **NLOS Sensing** in computer vision and computational imaging, please open a Pull Request or an Issue.

## Entry Format

Please follow the formatting convention used in `README.md`:

```markdown
- **Paper Title** *(Venue Year)*  
  Author 1, Author 2, Author 3  
  [[Paper]](https://doi.org/...) [[arXiv]](https://arxiv.org/abs/XXXX.XXXXX) [[Code]](https://github.com/org/repo) [[Dataset]](https://huggingface.co/datasets/...) [[Project]](https://example.org/)  
  One-sentence technical summary highlighting the waveform or transient modeling contribution.
```

## Guidelines

1. **Scope**: Keep entries focused on full-waveform LiDAR, transient / time-resolved imaging, SPAD / dToF histogram vision, scattering-media active imaging, or directly enabling datasets and simulators. Avoid discrete-return-only point-cloud works unless they model continuous waveform/beam physics or directly pair with raw dToF histograms.
2. **Complete Author Lists**: List all authors in full (avoid `et al.` unless a paper has more than 20 authors).
3. **Chronological Ordering**: Sort entries reverse-chronologically within each section. Within the same year, place peer-reviewed journal/conference publications ahead of `arXiv` preprints. Please update `arXiv` venue tags once a paper is accepted to a peer-reviewed venue.
4. **Verified Canonical Links**: Prefer canonical links (`[[Paper]]` via DOI or CVF/OpenReview, `[[arXiv]]`, official `[[Code]]`, `[[Dataset]]`, `[[Project]]`) and verify that every URL resolves cleanly before opening a PR.
5. **Concise Descriptions & Cross-References**: Keep each summary to one clear, factual sentence. Place each paper in its most relevant section and add a brief cross-reference rather than duplicating entries.
