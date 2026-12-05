![Ideogram 4 for ComfyUI](https://raw.githubusercontent.com/acdevmedia/comfyui-ideogram/develop/docs/banner.png)

**Make posters, signs, logos and pictures with text that's actually readable.** This listing runs the open-weight Ideogram 4 models (base and fal's fast *Instant* version) in ComfyUI. Everything installs itself.

> **New to Runpod?** A *Pod* is a GPU computer you rent by the hour. This Hub listing sets it up for you. You pay while it runs, so **Terminate** it when you're done.

## Before you start (one time, 5 minutes)

1. Sign up at [huggingface.co](https://huggingface.co/join) and accept the terms on **both** model pages (each one separately):
   [ideogram-4-nf4-diffusers](https://huggingface.co/ideogram-ai/ideogram-4-nf4-diffusers) and [ideogram-v4-instant](https://huggingface.co/fal/ideogram-v4-instant).
2. Create a **Read** token at [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens).
3. In Runpod open **Settings → Secrets**, add a secret named exactly **`HUGGINGFACE_TOKEN`** and paste the token.

## Start in 4 steps

1. Click **Deploy**, pick the **Pod** option, choose a **48 GB** GPU (**L40S** is fastest, A40 and RTX A6000 work) and keep the **200 GB** disk. You don't need an 80 GB card.
2. Open the Pod's **Logs**. The first start downloads the models, which takes several minutes.
3. Wait until the logs say ComfyUI is ready.
4. Click **Connect → HTTP 8000 (ComfyUI)**.

## Make your first image

| Workflow | Use it for |
|---|---|
| **02 Distilled Text to Image** ⭐ | fast results in 8 steps, start here |
| 01 Base Text to Image | the full model, 20 steps |
| 03 / 04 Image to Image | a variation of a picture you upload |
| 10 Advanced Structured Caption | writing the layout yourself |

Type a normal sentence and click **Run**. **Magic Prompt** turns it into the detailed caption Ideogram needs, so leave it on. The **Caption sent to the model** panel shows what it wrote.

**Want words in the picture?** Put them in **`text_in_image`**, for example `GRAND OPENING`. Leave it blank for no lettering. You can also set `background` and `style`.

The canvas is 1280 × 720 by default. The seed changes every run; fix it to repeat an image. There's no negative prompt, so describe what you *do* want.

## Save your images

- Right-click a result and choose **Save Image**.
- **The disk is temporary.** Download what you want to keep before you stop or terminate the Pod.

## Tips

- **"Gated" or 401 in the logs?** Accept the terms on both model pages with the same account as your token.
- **Image to image** makes a *variation*, not a precise edit. For edits, use the Qwen Image Edit template.
- **Connect shows 403?** Open `https://<your-pod-id>-8000.proxy.runpod.net` in a new tab.

## Serverless (advanced)

You can also deploy this listing as a **Serverless** load-balancer endpoint instead of a Pod. Set minimum and maximum workers to **1** so uploads and the queue stay on one worker, and send your Runpod API key in the `Authorization` header. For use in a browser, a Pod is much simpler.

📖 **Full guide** (presets, caption overrides, every setting): [github.com/acdevmedia/comfyui-ideogram](https://github.com/acdevmedia/comfyui-ideogram)
