# Outfit Compatibility Prediction and Diagnosis with Multi-Layered Comparison Network


<div align=center>
<img src="./exp/diagnosis.png" width="80%" height="80%" />
</div>

<div align=center>
<img src="./exp/demo1.gif" width="80%" height="80%" />
</div>

Paper: 
**Outfit Compatibility Prediction and Diagnosis with Multi-Layered Comparison Network**

by Xin Wang, Bo Wu, Yueqi Zhong. 
Published at ACM MM 2019 in Nice, France.

[[Paper](https://dl.acm.org/doi/10.1145/3343031.3350909)] [[Arxiv](https://arxiv.org/abs/1907.11496)] [[Demo](https://outfit-diagnosis.herokuapp.com)]

## Contents of this repository

* [mcn](./mcn): Main program source code
* [data](./data): **Polyvore-T** datasets based on [Polyvore](https://github.com/xthan/polyvore-dataset).
* [baselines](./baselines): Compared baselines in our experiment
* [exp](./exp): Experiment details, scripts and results etc.

## Requirements

The modernized stack runs inside the `fashion-modern1` conda environment with Python 3.10.18. To reproduce it:

```bash
conda create -n fashion-modern1 python=3.10
conda activate fashion-modern1
pip install --upgrade pip
pip install --upgrade setuptools
pip install --upgrade wheel
pip install -r modern-requirements.txt
```

After installing, confirm the environment matches our reference setup (It's ok if some things are different, but we used numpy<2 during testing.):

```bash
python --version     # expected: Python 3.10.18 or similar
pip list             # torch 2.2.2 / torchvision 0.17.2 / dash 3.2.0 / dbc 2.0.4 / matplotlib 3.10.7 / numpy 1.26.4 / scipy 1.15.3 / scikit-learn 1.7.2 
```

See [MODERNIZATION.md](./MODERNIZATION.md) for detailed migration notes from the legacy PyTorch 1.x stack.

## Usage

1. Download the original [Polyvore](https://github.com/xthan/polyvore/) dataset, then unzip the file and put the `image` directory into `data` folder. The actual dataset is at kaggle https://www.kaggle.com/datasets/dnepozitek/maryland-polyvore-images/data and you can download it there (it is not actually on github). It should be like 14GB.

The authors say you should do this stuff, but you can also run it as an app (next section).

2. Train (don't do this)

   ```sh
   cd mcn
   python train.py
   ```

3. Evaluate

   ```
   python evaluate.py
   ```

4. Visualize outfit diagnosis

   ```
   cd exp
   python diagnosis.py
   ```


5. Automatically revise outfit

   ```
   python revision.py
   ```

## Running it as an app in your browser
The instructions from this are in app/README.md

You should get output like this:

```terminal
(fashion-modern1) your_username@YourComputer app % python main.py
Load options...
Dash is running on http://0.0.0.0:8050/
```
# End of Selection
```

Then you can copy that URL into your web browser and hope it works.

## Prediction Performance

Pretrained model weights can be found in the links. The train, validation and test split is provided in [data](./data/).

|                                                                              |    AUC    |   FITB    |
| :--------------------------------------------------------------------------- | :-------: | :-------: |
| Pooling                                                                      |   88.35   |   57.28   |
| Concatenation                                                                |   83.40   |   52.91   |
| Self-attention                                                               |   79.65   |   48.60   |
| [BiLSTM](https://drive.google.com/open?id=1WaUP0X-ytZ05HYzeHmdBSzT9gcjF1c46) |   74.82   |   46.02   |
| [CSN](https://drive.google.com/open?id=1EYwtJBRMFxRDzQs7JNYQhp2TpRF2fw9r)    |   84.90   |   57.06   |
| [Ours](https://drive.google.com/open?id=1WAErKHDmDfamZQt90wAOC5Db04euIeIP)   | **91.90** | **64.35** |

## Demo

A demo application is in the [app](./app) directioy. You can run it locally by go to [app](./app) directory then use command ``python main.py``.

More guide can be found in [here](./app/README.md).

## Cite

Please cite our paper if you use or refer this code:

```
@inproceedings{wang2019diagnosis,
  title={Outfit Compatibility Prediction and Diagnosis with Multi-Layered Comparison Network},
  author={Xin Wang, Bo Wu and Yueqi Zhong},
  booktitle={ACM International Conference on Multimedia},
  year={2019}
}
```
