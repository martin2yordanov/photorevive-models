# PhotoRevive models

Core ML model files that the PhotoRevive Mac app downloads when the user turns on a
generative mode. The app checks every part against the SHA-256 in its build, joins the
parts into one Apple Archive and unpacks it. Photos are processed on the Mac only.

The files are attached to the releases of this repository (each part is under 2 GB).

| Pack | Mode in the app | Source | License |
|---|---|---|---|
| `Kandinsky.aar.part-*` | Fine Detail | [kandinskylab/Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0) (commit `124c46d`), transformer in 5 parts with int8 weights; VAE from FLUX.1-schnell | MIT; VAE Apache-2.0 |
| `SD.aar.part-*` | Дорисуване | [stable-diffusion-v1-5](https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5) + [ControlNet 1.1 Tile](https://huggingface.co/lllyasviel/control_v11f1e_sd15_tile), converted with [apple/ml-stable-diffusion](https://github.com/apple/ml-stable-diffusion) | CreativeML Open RAIL-M (its use restrictions apply); ControlNet OpenRAIL |

Each archive contains the license files of its models.

To unpack by hand:

```bash
cat Kandinsky.aar.part-* > Kandinsky.aar && aa extract -i Kandinsky.aar -d .
```
