# Brasil, Escada, PE-045

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24729625.svg)](https://doi.org/10.5281/zenodo.24729625)

**FloodCar in-vehicle road-flood dataset.** Every frame of one smartphone video recorded from inside a car in
Escada, Pernambuco (PE), Brazil, in two versions: the original frame and the frame processed by the
FloodCar road-condition model (instance masks, class and confidence). The original video is attached to the
release. Faces and vehicle licence plates are blurred in every file.

Drive along the PE-045 state highway, a rural road between hills, with a pedestrian on the roadside.

| Property | Value |
|---|---|
| Country / state / city | Brazil / Pernambuco (PE) / Escada (Massauassu) |
| Road | PE-045 (state highway) |
| GPS at the start of the recording | -8.3200, -35.2541 (altitude 106 m) |
| Recording date | 2026-09-03 |
| Device | smartphone, rear camera, filming the road through the windshield |
| Frames | 405 (`frame_0000.jpg` … `frame_0404.jpg`) |
| Frame rate | 30.00 FPS |
| Duration | 13.5 s |
| Resolution | 960 × 1280 px |
| Licence | [CC BY 4.0](LICENSE) |

## Contents

```text
original/     405 JPEG frames (quality 95), as recorded, with faces and licence plates blurred
processado/   the same 405 frames with the FloodCar segmentation drawn on top
anonimizacao.json   frame count, frame rate, size and number of blurred areas
CITATION.cff  citation metadata
```

**Video:** [`brasil-escada-pe-045.mp4`](https://github.com/ygsl2/brasil-escada-pe-045/releases/download/v1.0/brasil-escada-pe-045.mp4) in the [v1.0 release](https://github.com/ygsl2/brasil-escada-pe-045/releases/tag/v1.0). It is the original recording
with the same blurring, original audio and the original metadata (date and GPS). Videos are attached to
releases instead of the repository because GitHub limits repository files to 100 MB.

Frame `frame_NNNN.jpg` is frame number `NNNN` (counting from 0) of the video. Its time is about
`NNNN / 30.00` s; smartphone videos have a slightly variable frame rate, so use the video for exact
timestamps.

## Processed frames (`processado/`)

Each frame was segmented independently (no temporal aggregation) with the FloodCar model:

| Item | Value |
|---|---|
| Model | FloodCar **v5c**, YOLOv8n-Seg (instance segmentation, ≈3.4 M parameters) |
| Training | COCO-pretrained `yolov8n-seg.pt`, 640 px, AdamW (lr0 = 0.00125), batch 16, up to 150 epochs with early stopping (patience 30), Ultralytics 8.4.190 |
| Inference | 640 px, confidence threshold τ = 0.40 |
| Classes | `flooded`, `attention` (attention point), `wet`, `dry` |

Each detection is drawn as a coloured mask, a box and the label `class confidence`. The masks were computed on
the **unblurred** frame and drawn on the blurred one, so blurring does not change the detections. The model
weights are not part of this dataset.

## Privacy

Faces, the head of every detected person and vehicle licence plates were blurred (pixelation followed by a
Gaussian blur) in the original frames, the processed frames and the video. Detectors: YOLOv11 licence plates
(`morsetechlab/yolov11-license-plate-detection`), YOLOv11n faces (`AdamCodd/YOLOv11n-face-detection`) and
YOLOv8n COCO persons. Areas found in the 3 previous and 3 following frames are also blurred, to cover frames in
which a detector misses. 243 areas were blurred in total.

The results reported by the authors were obtained on the unblurred frames, which are available from the
authors for research purposes upon request. Traffic signs are not blurred. If you appear in this dataset and
want an area removed, please open an issue.

## How to cite

de Lima, Y.G.S., Cavalcanti, D.J.M.: Brasil, Escada, PE-045: FloodCar in-vehicle road-flood dataset (v1.0.1). Zenodo (2026). https://doi.org/10.5281/zenodo.24729625

```bibtex
@misc{floodcar_brasil_escada_pe_045,
  author       = {de Lima, Yulle Gustavo Siqueira and Cavalcanti, David Junio Mota},
  title        = {Brasil, Escada, PE-045: FloodCar in-vehicle road-flood dataset},
  year         = {2026},
  publisher    = {Zenodo},
  version      = {v1.0.1},
  doi          = {10.5281/zenodo.24729625},
  url          = {https://doi.org/10.5281/zenodo.24729625}
}
```

## Licence

[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE): you may share and adapt the data for any
purpose, including commercially, as long as you cite the dataset as above.

---

### PT-BR

Todos os quadros de um vídeo gravado por celular de dentro de um carro em Escada – PE, Brasil, na via PE-045, em duas versões: o quadro original (`original/`) e o quadro processado
pelo modelo FloodCar v5c (`processado/`, máscaras, classe e confiança, τ = 0,40). O vídeo original está anexado à
[release v1.0](https://github.com/ygsl2/brasil-escada-pe-045/releases/tag/v1.0). Rostos e placas de veículos estão borrados em todos os arquivos. Licença CC BY 4.0:
pode usar, inclusive comercialmente, desde que cite o dataset.
