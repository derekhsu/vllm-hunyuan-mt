 # vllm-hunyuan-mt

 這個 repo 提供一個可直接用於 **Hunyuan-MT / Hunyuan-MT-Chimera** 的 `vLLM` Docker image，已發布到 Docker Hub：

 - `derekhsu/vllm-hunyuan-mt:latest`

 這個 image 的目的，是把官方 README 中提到的 `vLLM` 推論環境預先封裝好：

 - 基底映像：`vllm/vllm-openai:v0.10.2`
 - 額外安裝官方建議的 `transformers` 版本：
   - `git+https://github.com/huggingface/transformers@4970b23cedaf745f963779b4eae68da281e8c6ca`

 ## 與官方說明的對應關係

 依照 [Tencent-Hunyuan/Hunyuan-MT](https://github.com/Tencent-Hunyuan/Hunyuan-MT) 官方 README，使用 `vLLM` 推論時：

- 需使用 `vLLM v0.10.0` 之後的版本
- 需搭配指定的 `transformers` commit
- 啟動方式可對齊 `vLLM` CLI / Docker image，使用 `vllm serve`

本 repo 的 image 就是把上述環境先打包好，因此你不需要再手動進容器安裝相依套件。

 ## 前置需求

 請注意，這個 image **建置** 可以由 GitHub Actions 完成，但 **執行推論** 仍需具備 GPU 環境。

 - 作業系統：Linux
 - GPU：NVIDIA GPU
 - Docker
 - NVIDIA Container Toolkit

 `Mac` 可以負責編輯 Dockerfile、推送 GitHub、觸發 CI 建置，但通常**不能直接拿這個 image 在本機做 CUDA 推論**。

 ## 取得 image

 ```bash
 docker pull derekhsu/vllm-hunyuan-mt:latest
 ```

 也可以拉特定 tag，例如：

 ```bash
 docker pull derekhsu/vllm-hunyuan-mt:sha-b4d234c
 ```

 若之後有版號釋出，也可以使用：

 ```bash
 docker pull derekhsu/vllm-hunyuan-mt:v0.1.0
 ```

 ## 準備模型

 官方 README 的範例是先把模型下載到本地，再把 `MODEL_PATH` 指向模型目錄。這裡建議也採用同樣方式。

 可使用的模型包含：

 - `tencent/Hunyuan-MT-7B`
 - `tencent/Hunyuan-MT-7B-fp8`
 - `tencent/Hunyuan-MT-Chimera-7B`
 - `tencent/Hunyuan-MT-Chimera-7B-fp8`

 建議你先在主機上準備好模型資料夾，例如：

 ```bash
 export MODEL_PATH=/data/models/Hunyuan-MT-7B
 ```

 ## 啟動 vLLM OpenAI 相容 API
 
 `vLLM` 的本機 CLI 啟動方式是 `vllm serve <model> ...`。但對 `vllm/vllm-openai` 這類 Docker image，官方文件的寫法是在 `docker run` 的 image 名稱後直接傳入 `--model ...` 等參數。
 
 也就是說：
 
 - 本機 / 裸機：使用 `vllm serve`
 - Docker：直接在 image 後傳入 server 參數，不需要再手動多寫一次 `vllm serve`
 
 如果你只是要快速測試，使用 `--rm -it` 會比較方便；如果你要長時間背景執行服務，建議改用 `-d`。
 
 ### 本機 CLI
 
 ```bash
 vllm serve tencent/Hunyuan-MT-7B \
   --host 0.0.0.0 \
   --port 5001 \
   --trust-remote-code \
   --tensor-parallel-size 1 \
   --dtype bfloat16 \
   --quantization experts_int8 \
   --served-model-name hunyuan
 ```
 
 ### 快速測試
 
 ```bash
 docker run --rm -it \
   --runtime nvidia \
   --gpus all \
   --ipc=host \
   -p 8000:8000 \
   -v ${MODEL_PATH}:${MODEL_PATH} \
   -e MODEL_PATH=${MODEL_PATH} \
   derekhsu/vllm-hunyuan-mt:latest \
   --model ${MODEL_PATH} \
   --host 0.0.0.0 \
   --port 8000 \
   --trust-remote-code \
   --tensor-parallel-size 1 \
   --dtype bfloat16 \
   --served-model-name hunyuan
 ```
 
 ### 正式背景部署
 
 ```bash
 docker run -d \
   --name vllm-hunyuan-mt \
   --restart unless-stopped \
   --runtime nvidia \
   --gpus all \
   --ipc=host \
   -p 8000:8000 \
   -v ${MODEL_PATH}:${MODEL_PATH} \
   -e MODEL_PATH=${MODEL_PATH} \
   derekhsu/vllm-hunyuan-mt:latest \
   --model ${MODEL_PATH} \
   --host 0.0.0.0 \
   --port 8000 \
   --trust-remote-code \
   --tensor-parallel-size 1 \
   --dtype bfloat16 \
   --served-model-name hunyuan
 ```
 
 如果你的模型是從 Hugging Face 直接拉取，而不是先下載到本地，也可以對齊官方文件掛載 cache：

```bash
docker run --rm -it \
  --runtime nvidia \
  --gpus all \
  --ipc=host \
  -p 8000:8000 \
  -v ~/.cache/huggingface:/root/.cache/huggingface \
  -e HF_TOKEN=${HF_TOKEN} \
  derekhsu/vllm-hunyuan-mt:latest \
  --model tencent/Hunyuan-MT-7B \
  --host 0.0.0.0 \
  --port 8000 \
  --trust-remote-code \
  --tensor-parallel-size 1 \
  --dtype bfloat16 \
  --served-model-name hunyuan
```

 如果你要跑官方文件中提到的量化版本，可依模型型態額外增加參數：

 - Int8:

 ```bash
 --quantization experts_int8
 ```

 - Int4 GPTQ:

 ```bash
 --quantization gptq_marlin
 ```

 - FP8 KV Cache:

 ```bash
 --kv-cache-dtype fp8
 ```

 ## 測試 API

 官方 README 使用 OpenAI 相容的 `/v1/chat/completions` 介面，下面是可直接測試的 `curl` 範例：

 ```bash
 curl http://127.0.0.1:8000/v1/chat/completions \
   -H 'Content-Type: application/json' \
   -d '{
     "model": "hunyuan",
     "messages": [
       {
         "role": "user",
         "content": [
           {
             "type": "text",
             "text": "請把這句英文翻譯成繁體中文，不要額外解釋：It is on the house."
           }
         ]
       }
     ],
     "max_tokens": 2048,
     "temperature": 0.7,
     "top_p": 0.6,
     "top_k": 20,
     "repetition_penalty": 1.05,
     "stop_token_ids": [127960]
   }'
 ```

 上述採用的推論參數，也是依官方 README 建議值整理而來：

 - `temperature: 0.7`
 - `top_p: 0.6`
 - `top_k: 20`
 - `repetition_penalty: 1.05`

 ## 官方 Prompt 建議

 官方 README 中對翻譯任務建議的 prompt 形式如下。

 ZH <=> XX：

 ```text
 把下面的文本翻译成<target_language>，不要额外解释。

 <source_text>
 ```

 非 ZH <=> XX：

 ```text
 Translate the following segment into <target_language>, without additional explanation.

 <source_text>
 ```

 如果你是在自己的應用中組裝 `messages`，建議沿用上述格式，以貼近官方建議用法。

 ## 常見注意事項

 - `--trust-remote-code` 會允許載入模型倉庫中的遠端程式碼，請只在信任模型來源時使用
 - `tensor_parallel_size` 請依 GPU 數量調整
 - 若模型放在 Hugging Face 私有或受限 repo，請自行處理 Hugging Face 驗證
 - 這個 image 只負責提供推論環境，不包含模型權重本身

 ## 建置來源

 本 image 由 GitHub Actions 自動建置並推送到 Docker Hub：

 - GitHub repo：`https://github.com/derekhsu/vllm-hunyuan-mt`
 - Docker Hub repo：`https://hub.docker.com/r/derekhsu/vllm-hunyuan-mt`

 觸發規則：

 - push 到 `main`
 - push `v*` tag
 - 手動執行 workflow

 ## 參考資料

 - Hunyuan-MT 官方 repo：`https://github.com/Tencent-Hunyuan/Hunyuan-MT`
 - Hunyuan-MT 官方 README：`https://github.com/Tencent-Hunyuan/Hunyuan-MT?tab=readme-ov-file`
 - Docker Hub image：`https://hub.docker.com/r/derekhsu/vllm-hunyuan-mt`
