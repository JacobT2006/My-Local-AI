---
tags:
  - how-to/ollama
  - windows
---

# Find or move Ollama model files on Windows

Ollama model storage is separate from the Ollama application. The default Windows model directory is usually:

```text
%USERPROFILE%\.ollama\models
```

Paste that path into File Explorer's address bar. The model store contains manifests and content-addressed blobs; avoid renaming or editing files inside it by hand.

## Move the model store to another drive

The supported way to choose a different location is the `OLLAMA_MODELS` environment variable.

1. Quit Ollama from the system tray so the server is stopped.
2. Create a destination folder, for example `D:\OllamaModels`.
3. If you already have models, copy the existing `models` directory contents to the destination while Ollama is stopped. Keep the original until the new location is verified.
4. In Windows, open **Edit environment variables for your account**. Create or update the user variable:

   ```text
   Name:  OLLAMA_MODELS
   Value: D:\OllamaModels
   ```

5. Relaunch Ollama from the Start menu. Check the model list:

   ```powershell
   ollama list
   ```

If models are missing, confirm the variable points to the directory containing the Ollama model store, restart Ollama, and re-check. Do not delete the old copy until the new location is working.

To see which model is loaded and how it is using memory, run `ollama ps`.

The app's install location and logs are different from model storage and can vary by version. For current environment-variable behavior, see the [Ollama FAQ](https://docs.ollama.com/faq).
