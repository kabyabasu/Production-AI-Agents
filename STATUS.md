# Homework 1 status

## Setup (new machine)

```bash
uv sync --extra notebooks
uv run jupyter lab
```

Open `01-consistent-media-generation-on-serverless-gpus/code/nb-homework1.ipynb`.

Not in git (see `.gitignore`): `.venv/`, `.env` (Endpoint URL + token), `runs/` (generated
assets — not created yet). `.env` is recreated by running the notebook's first cell, which
prompts for the Endpoint URL and token.

## Where things stand

- Notebook generates 10 comic-panel assets (an original Gaulish hero, "Vercos", meeting a
  generic unnamed modern-day leader in 5 countries: USA, China, India, Australia, Japan),
  then computes cost per asset via `calculate_cost`, projected to N = 1000.
- First Endpoint attempt (`sana-endpoint-4`) was created on **NVIDIA B300 NVLink** by
  mistake (console defaulted to it instead of L40S) and went to **Error** status:
  `torch.AcceleratorError: CUDA error: no kernel image is available for execution on the
  device` — the Sana container's PyTorch/CUDA build doesn't support B300 yet.
- **Next step:** delete that Endpoint, recreate via the
  [Sana template](https://console.nebius.com/serverless/endpoint/create?template=sana),
  explicitly picking **L40S** this time. Once it's `Running`, get its endpoint URL,
  paste it into the notebook's connect cell (or `.env`), and set
  `ENDPOINT_GPU = "L40S"` / `PRICE_PER_HOUR = 0.75` in the notebook (currently set to
  `"B300"` / `4.50` from the failed attempt — revert these once back on L40S).
- Not yet run: the 10-asset generation cell, the cost-math cell, or the answers cell.
- Homework questions to answer once a run completes:
  [homework.md](https://github.com/DataTalksClub/production-ai-agents-for-media-generation/blob/main/cohorts/2026/homework/01-consistent-media-generation-on-serverless-gpus/homework.md).
