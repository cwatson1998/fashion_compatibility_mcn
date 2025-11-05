# Modern Stack Porting Notes

This repository was originally coupled to PyTorch 1.0 era APIs. The following adjustments keep the project working on the `fashion-modern` environment (Python 3.10, torch 2.2.2, torchvision 0.17):

- Replaced the deprecated `torch.utils.model_zoo.load_url` calls across the MCN and baseline ResNet backbones with `torch.hub.load_state_dict_from_url`, which is the supported loader in modern PyTorch releases.
- Swapped every `torch.device("cuda:0")` constant for a capability check (`torch.device("cuda" if torch.cuda.is_available() else "cpu")`) so scripts fall back gracefully when CUDA is unavailable.
- Updated training loops to zero gradients through `optimizer.zero_grad(set_to_none=True)` instead of `model.zero_grad()` to match PyTorch 2.x best practices and avoid warnings.
- Migrated module backward hooks to `register_full_backward_hook` and tear them down after use; `register_backward_hook` was removed, and leaving hooks registered across calls leaked references.
- Updated the Dash UI launcher to use `app.run(...)` with a fallback to `run_server(...)`, covering the Dash 3 API rename that otherwise raises `ObsoleteAttributeException`.
- Relaxed the diagnosis hook expectations so we capture whichever gradient tensor PyTorch surfaces (input or weight) instead of indexing into `grad_in[1]`; frozen layers in PyTorch 2.x no longer populate weight grads, so this keeps the incompatibility visualization working.
- Ensured tensor scaffolding stays on the active device (for example, `CompatModel.forward` now seeds zero tensors with `out.new_zeros(())`) to prevent CPU/GPU mismatch errors when optional losses are disabled.
- Bumped our pinned dependency versions in `requirements.txt` and `modern-requirements.txt` to PyTorch 2.2.2, torchvision 0.17.2, and the corresponding modern scientific stack so new environments install compatible wheels.

With these changes you can train, evaluate, and run diagnosis scripts directly inside `conda activate fashion-modern`. Reinstall requirements via `pip install -r modern-requirements.txt` if you create a fresh environment. Report any remaining migration quirks in issues so we can continue polishing the modern stack. 
