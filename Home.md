# neroRL
[GitHub Repository](https://github.com/PG649-3D-RPG/neroRL)

## Setup

### Clone neroRL and enter folder
* `git clone https://github.com/PG649-3D-RPG/neroRL.git`
* currently most advanced branch: `develop` -> `git checkout develop`
* `cd neroRL`

### Create & Install Conda Environment
* `conda create -n nero python=3.7`
* `conda activate nero`
* `conda install pytorch torchvision torchaudio cudatoolkit=11.3 -c pytorch` if cuda is available 
* or `conda install pytorch torchvision torchaudio cpuonly -c pytorch` if cuda is not available

### Install ml-Agents Enviroment
* `pip install mlagents-envs==0.28.0`

### Additional Dependencies
* `conda install docopt ruamel.yaml pip`
* `python -m pip install gym protobuf==3.20.* opencv-python matplotlib jinja2 tensorboard`
* Only on Windows: `pip install windows-curses==2.2.0`



## Training

### Configs
<details>
  <summary>enviroment</summary>
    
* `type` should be `Unity` for our project
* `name` should point to the unity build executable without the file ending or `"editor"` if the unity editor should be used as the training environment 
* `frame_skip` should be `1` for unity builds, because it serves the same role as the decision requester
* `reset_params`
    * `start-seed` seed for the first run
    * `num-seeds` number of different seed. Seeds are counted up from start-seed to start-seed+num-seeds
  
</details>
<details>
  <summary>model</summary>
    
* `load_model` should be `True` if the training should start with an existing model as base
* `model_path` points to the pt-File of the other model. Only used when `load_model` is `True`
* `checkpoint_interval` how many updates should happen before a new checkpoint is reached and the model is exportet as an .pt and .onnx File
* `value_activation` the activation function for the value network. Default is `tanh`
* `policy_activation` the activation function for the policy network. Default is `swish`
* `vec_encoder` `linear` adds a linear layer before the network to encode the observations, with `none` no layer is added
* `num_vec_encoder_units` size of the encoder layer. Default is `128`
* `num_hidden_layers` number of hidden layers in the network. Total number of layers is 1 [if vec_encoder] + `num_hidden_layers` + 1 [prehead] + 1 [head]
* `num_hidden_units` size of the hidden layers
* `num_hidden_pre_head` size of the prehead layer
* `tanh_squashing` should be `False`, becuase it does not work correctly
* `normalize_observations` should be `True` for better results
  
</details>

<details>
  <summary>evaluation</summary>
    
* `evalue` if `True` the run is not used to train, but instead to evalue the loaded model. Does not work at the moment
* `n_workers` number of parallel executed unity builds during the evaluation. Will only be used it `evaluate` is `True`
* `seeds` a list of seeds that should be used for the evaluation, e.g. [1001, 1002, 1003, 1004, 1005]
* `interval` defines how often the results are evaluated
  
</details>

<details>
  <summary>sampler</summary>
    
* `type` should be `TrajectorySampler`
* `n_workers` number of parallel executed unity builds during the training. Will only be used it `evaluate` is `False`
* `buffer_size` how many steps can be sampled and stored from one agent. Should be greater than `batchsize/(n_workers*n_agents)` to ensure no overflow happens
* `batch_size` number of sampled steps per update
  
</details>

<details>
  <summary>trainer</summary>
    
* `algorithm` the algorithm used for trainig. Should be `PPO`
* `resume_at` start the traing from this point. The trainer will forwards the scheduled hyper parameters to the here defined point before starting the training. To start a new training this entry should be `0`
* `gamma` the gamma parameter from PPO
* `lamda` the lamda parameter from PPO
* `updates` defines how many updates should be done before the training is finished
* `epochs` defines the number of epochs per update
* `n_mini_batches` number of mini batches created from each batch
* `value_coefficient`
* `max_grad_norm`
* `share_parameters` if `True` the networks share the vec_encoder layer and the hidden layers. If `False` they are created as completly different networks
* `normalize_advantage`defines how the advantages should be normalized. There are three options: `none` ,`minibatch` and `batch`. At the moment we would recommend to use `minibatch`.
* `learning_rate_schedule` defines how the learning rate should change during the training. If it should be constant set `initial`=`final`
    * `initial` the initial value
    * `final` the final value
    * `power` how fast it shold decay e.g. `1` is linear decay and `2` is squared decay
    * `max_decay_steps` after this many steps the final value is reached
* `beta_schedule` defines how the beta parameter should change during the training. If it should be constant set `initial`=`final`
    * `initial` the initial value
    * `final` the final value
    * `power` how fast it shold decay e.g. `1` is linear decay and `2` is squared decay
    * `max_decay_steps` after this many steps the final value is reached
* `clip_range_schedule` defines how the clip range  should change during the training. If it should be constant set `initial`=`final`
    * `initial` the initial value
    * `final` the final value
    * `power` how fast it shold decay e.g. `1` is linear decay and `2` is squared decay
    * `max_decay_steps` after this many steps the final value is reached

  
</details>

<details>
  <summary>Reference Config</summary>

Theoretically, the following reference config can be used for any (relatively similar) generated creature build using 16 environments / agents per build by simply changing the `environment/name` parameter to the new build path (`.x86_64` file without the file ending)

```
# This config file documents all available configurations for training, evaluating or enjoying (watching an agent play in realtime) a model!
# These are the defaults that are used if an incomplete config file was provided via the --config argument used.

### ENVIRONMENT CONFIG ###
environment:
  type: "Unity"
  # Environment Name (Unity environments have to specify the path to the executable)
  name: "/home/jannik/Documents/Projektgruppe/LiDo/Unity-Builds-Generated/2B_Generated_2611/2B_Generated_2611" #change this to the current build path
  frame_skip: 1
  last_action_to_obs: False
  last_reward_to_obs: False
  obs_stacks: 1
  grayscale: False
  resize_vis_obs: [84, 84]
  reset_params:
    start-seed: 0
    num-seeds: 100
    view-size: 3

### MODEL CONFIG ###
model:
  load_model: False #change this to True and the model_path to the path of the .pt file if you want to load a pre-trained model
  model_path: "/home/jannik/Documents/Projektgruppe/LiDo/checkpoints/2B_Generated/20221119-153629_6780/Generated2B-5100.pt"
  checkpoint_interval: 100
  policy_activation: "swish"
  value_activation: "relu"
  vis_encoder: "cnn"
  vec_encoder: "linear" # "linear", "none"
  num_vec_encoder_units: 512 # size of input layer
  hidden_layer: "default"
  num_hidden_layers: 2 # number of hidden layers
  num_hidden_units: 512 # size of each hidden layer
  num_hidden_pre_head: 512 # size of hidden layer in head (essentially an additional hidden layer)
  tanh_squashing: False # tanh squashing is buggy and should always be false
  normalize_observations: True # observation normalization should always be true


### EVALUATION CONFIG ###
evaluation:
  evaluate: False
  n_workers: 1
  seeds: [1001, 1002] #, 1003, 1004, 1005]
  interval: 50

### SAMPLER CONFIG
sampler:
  type: "TrajectorySampler"
  n_workers: 8
  worker_steps: 1024
  buffer_size: 900 #buffer size should be greater than batchsize/(n_workers*n_agents) # this value is currently set for 8 workers and 16 agents (=128 agents) with a batch_size of 102400
  batch_size: 102400

### TRAINER CONFIG ###
trainer:
  algorithm: "PPO"
  resume_at: 0
  gamma: 0.995
  lamda: 0.95
  updates: 10000
  epochs: 3
  refresh_buffer_epoch: -1
  n_mini_batches: 16
  value_coefficient: 0.5
  max_grad_norm: 0.5
  share_parameters: False
  normalize_advantage: "minibatch" #options: "none", "minibatch", "batch"
  learning_rate_schedule:
    initial: 3.0e-4
    final: 6.0e-6
    power: 1.0
    max_decay_steps: 10000
  beta_schedule:
    initial: 0.005
    final: 0.005
    power: 1.0
    max_decay_steps: 10000
  clip_range_schedule:
    initial: 0.2
    final: 0.2
    power: 1.0
    max_decay_steps: 10000
```

</details>

### Start Training
* navigate into neroRL repository folder
* `python -m neroRL.train --config=./configs/<your-conf>.yaml --run-id=<Your_Run_Id> --worker-id=<port-number> --out=<./output/path/...>`
    * `--config` the path to the config file used for the training run
    * `--run-id` the id of the training run. Subfolders will automatically be added containing the current date and time, therefore reusing the same `run-id` is possible.
    * `--worker-id` the id for the first worker, the ids for the other workers will be offset from this. `worker-id` only needs to be set if port clashes exist when starting the training. Usually `--worker-id=6700` works fine.
    * `--out` the path to the output folder which will contain checkpoints, logs and summaries.


### Output
* Training outputs files to 3 relevant folders

#### checkpoints
* `neroRL/checkpoints/` or `<out>/checkpoints`
* The checkpoints folder contains subfolders for each `run-id` which contain subfolders for each `<DateTime>` a training was started using that run-id.
* checkpoints are exported in specified intervals (`config: model/checkpoint_interval`) if the number of the current update % the interval is 0 (i.e. an export always happens after update 0)
* The folders contain two types of files
    * `<run-id>-<Update>.pt` contains the model paramaters at the end of `<Update>` which are exported using `torch.save()`. Specifying a path to such a `.pt` file as well as `model/load_model: True` in the config allows nero to continue the training with a pre-trained network
    * `<run-id>-<Update>.onnx` contains only the actor model including the normalization of the vector input using the running-mean and running-variance at the time of the Update. This `.onnx` can be added to an Agent in a Unity Environment to perform the trained action.

#### logs
* `neroRL/logs/` or `<out>/logs`
* The logs folder contains subfolders for each `run-id` which contain a log file `<DateTime>.log` a training was started using that run-id.

#### summaries
* `neroRL/summaries/` or `<out>/summaries`
* The summaries folder contains subfolders for each `run-id` which contain subfolders for each `<DateTime>` a training was started using that run-id.
* The folders contain tensorboard-summary files. These can be used to monitor training quality by calling `tensorboard --logdir .` inside of the summaries folder (conda nero environment needs to be active).


### End training
* The training is automatically ended when it reaches the specified number of updates (`config: trainer/updates`). 
* Training can always be manually stopped by pressing `ctrl+c`. This will export a checkpoint for the last update.
    * it is possible that `ctrl+c` needs to be pressed multiple times before all environments are properly closed


## Additional Information & Possible Workarounds
* When using LiDo3, there are two pre-installed conda environments.
    * `/work/mmarplei/grudelpg649/Jannik/neroEnv` contains all necessary dependencies to run nero on the LiDo3 cgpu01 knots
    * `/work/mmarplei/grudelpg649/Jannik/neroEnv_` contains all necessary dependencies to run nero on the LiDo3 knots of the ai chair
* When using LiDo3, `chmod 777 -R ./` should be called to set the proper permissions for all nero files as well as all build files. This will throw lots of `permission denied` errors, but will still work. 
    * After calling this, git will read the status of all files as changed, so pulling to update the nero version is not possible.
* It is often necessary to shutdown nero training by pressing `ctrl+c` repeatedly instead of just once, as the environments are not always shutdown correctly on the first try.
* Some Unity Builds will lead to huge amounts of debug output at the beginning and end of the training.
* If nero crashes with an exception during training, the workers will most likely not be shutdown correctly and neither the ports nor the ram will be released. Restarting the pc will fix this. On LiDo3, this will automatically be force cleared once the time allocation ends.
* When running nero on a cuda device, exporting a `.onnx` file (which happens in specified intervals) will lead to some warnings and debug output. The exported file should however still work.

