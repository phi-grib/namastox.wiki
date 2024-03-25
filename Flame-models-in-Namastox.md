NAMASTOX can execute local models implemented in Flame. It will use the structure of the compound entered in the General Information and send it to the models selected. The output will be used to fill a list of parameters/values

Requirements:
1. The task where the locals models will be presented should be labeled as "local_models" in the "method_link" column. This will call the endpoint /namastox/v1/models to obtain a list of models. From the GUI, the user can select the models and submitt a prediction.

2. Flame backend should be installed in the environment. This can be done moving to the flame source root and running 
```pip install -e .``` and the configure it by ```flame -c confid -d [models root dir]``` where the model root dir is the root of the ras. For example, if the ras are located in c:\namastox_data\ras, the models should live in c:\namastox\models and flame should be configured using ```flame -c config -d c:\namastox_data```
 
3. Since Flame will run from the namastox environment, some of the libraries will not be compatible with original Flame models. It is strongly recommended to refresh the models from within the namastox environment running ```flame -c manage -a refresh```

Pending:
* Get the units from the documentation
* Get uncertainty info for conformal models
* Obtain the model documentation in PDF and attach to the task documents


[Manuel Pastor, March 2024]
