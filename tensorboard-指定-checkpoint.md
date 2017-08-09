

现在的[tensorflow](https://www.tensorflow.org/) 还不支持在可视化的时候指定checkpoint，google了一些资料，[这里](https://stackoverflow.com/questions/42679552/how-can-i-select-which-checkpoint-to-view-in-tensorboards-embeddings-tab)提到使用projector_config.pbtxt文件，但是我配置了并没有成功，无意中打开模型训练log目录下的checkpoint文件，发现
**model_checkpoint_path: "path_log/*.ckpt"** 参数，修改之后成功
