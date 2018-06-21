# Chainer's Examples Execution Time on ClPy and CuPy

## Execution Environment
* src: v2.1.0a0
* Primary machine (furyx)
  * OS: Ubuntu 16.04.4 LTS
  * CPU: Core i7-4790
  * MEM: 16GB
  * GPU: AMD Radeon R9 Fury X
  * SDK: AMD APP SDK 3.0
* New Primary machine (vega)
  * OS: Ubuntu 16.04.4 LTS
  * CPU: Core i7-4790
  * MEM: 8GB
  * GPU: AMD Radeon Vega Frontier Edition (Air Cooled)
  * SDK: amdgpu-pro-17.50-511655
* Secondary machine (gf1060)
  * OS: CentOS 7.2.1511
  * CPU: Core i7-4790
  * MEM: 8GB
  * GPU: NVIDIA GeForce GTX 1060
  * SDK: CUDA 9.2
* New Secondary machine (titanv)
  * OS: Ubuntu 16.04.4 LTS
  * CPU: Core i9-7900X
  * MEM: 64GB
  * GPU: NVIDIA TITAN V
  * SDK: CUDA 9.2

## Example settings
### mnist
* src: chainer/examples/mnist/train_mnist.py
* cmd: `python train_mnist.py -g 0`
* execution time: See elapsed_time at epoch 20.

### ptb
* src: chainer/examples/ptb/train_ptb.py
* change: Change train_ptb.py as below to get elapsed_time.
* cmd: `python train_ptb.py -g 0 -e 1` [^0]
* execution time: See elapsed_time at epoch 20 iteration 1000.

```diff
diff --git a/examples/ptb/train_ptb.py b/examples/ptb/train_ptb.py
index 055a0dd96..ccd6cda96 100755
--- a/examples/ptb/train_ptb.py
+++ b/examples/ptb/train_ptb.py
@@ -238,7 +238,7 @@ def main():
     trainer.extend(extensions.LogReport(postprocess=compute_perplexity,
                                         trigger=(interval, 'iteration')))
     trainer.extend(extensions.PrintReport(
-        ['epoch', 'iteration', 'perplexity', 'val_perplexity']
+        ['epoch', 'iteration', 'perplexity', 'val_perplexity', 'elapsed_time']
     ), trigger=(interval, 'iteration'))
     trainer.extend(extensions.ProgressBar(
         update_interval=1 if args.test else 10))
```

### word2vec
* src: chainer/examples/word2vec/train_word2vec.py
* change: Change train_word2vec.py as below to get elapsed_time.
* cmd: `python train_word2vec.py -g 0`
* execution time: See elapsed_time at epoch 20.

```diff
diff --git a/examples/word2vec/train_word2vec.py b/examples/word2vec/train_word2vec.py
index 1e462b7bb..6b5929710 100755
--- a/examples/word2vec/train_word2vec.py
+++ b/examples/word2vec/train_word2vec.py
@@ -249,7 +249,7 @@ def main():
         val_iter, model, converter=convert, device=args.gpu))
     trainer.extend(extensions.LogReport())
     trainer.extend(extensions.PrintReport(
-        ['epoch', 'main/loss', 'validation/main/loss']))
+        ['epoch', 'main/loss', 'validation/main/loss', 'elapsed_time']))
     trainer.extend(extensions.ProgressBar())
     trainer.run()
```

## Chainer's Example Execution time(sec)
| machine      | gpu        | mnist    | ptb         | word2vec  |
| ------------ | ---------- | -------- | ----------- | --------- |
| primary      |       furyx|  205.135 | 1366.02[^1] | 340.445   |
| new primary  |        vega|   87.642 |  648.35     | 390.061   |
| secondary    |gf1060(clpy)|  100.958 |  540.14[^1] | 131.609   |
| new secondary|titanv(clpy)|   66.049 |  453.46     | 191.171   |
| secondary    |gf1060(cupy)|   41.042 |             |  42.254   |
| new secondary|titanv(cupy)|   39.323 |  153.91     |  26.971   |

[^0]: To avoid too long execution time, we use -e 1 option.

[^1]: Exit execution after 1000 iteration, due to too long execution time.

[^2]: `Memory access fault` If you want read more detail see issue #12

[^3]: `clpy.backend.opencl.exceptions.OpenCLRuntimeError: UNKNOWN ERROR` If you want read more detail see #13