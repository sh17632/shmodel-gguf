# NOTICE

This repository contains modified model weights derived from Qwen models.

## Qwen2.5 / 大肥鱼 v2-60

Qwen is licensed under the Qwen RESEARCH LICENSE AGREEMENT, Copyright (c) Alibaba Cloud. All Rights Reserved.

Built with Qwen. Improved using Qwen.

The `Dafeiyu-v2-60-Q4_K_M.gguf` file is a modified derivative of Qwen2.5-3B-Instruct. Changes made:

- LoRA fine-tuning with project-specific data;
- merging the LoRA adapter into the base model;
- converting the merged model to GGUF;
- quantizing to Q4_K_M.

The Qwen Research License restricts use to non-commercial research/evaluation. See `LICENSES/Qwen-Research-License.txt` for the complete terms.

## Qwen3.5 / A1.0.1 and A1.0.1-Furina

Qwen3.5-4B is licensed under the Apache License, Version 2.0. See `LICENSES/Apache-2.0.txt`.

These models are modified derivatives of Qwen3.5-4B. Changes made:

- LoRA fine-tuning with project-specific data;
- merging the LoRA adapter into the base model;
- converting the merged text model to GGUF (MTP layer excluded);
- quantizing to Q4_K_M.

## Fan-work disclaimer

Furina is a character from Genshin Impact, owned by miHoYo/HoYoverse. The Furina model is an unofficial fan-work test and is not affiliated with or endorsed by miHoYo/HoYoverse.

大肥鱼 is a community-created personification inspired by the DeepSeek brand and is not an official DeepSeek product. This project is not affiliated with or endorsed by DeepSeek.

This is a test fan-work release and may be removed at any time.
