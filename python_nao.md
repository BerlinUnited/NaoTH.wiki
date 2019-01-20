To execute python code on the nao you can just copy the code on the nao and exceute it. By default python 2.7 is available on the nao.

If you want access to the nao specific functions (joint, ...) you should use the naoqi provided api. Naoqi acts as an broker and gives you the ability to access the shared memory of the nao and therefore manipulating joint, perception, ... 

An overview, how naoqi works can be found here: http://doc.aldebaran.com/2-4/dev/naoqi/index.html#naoqi-overview

In order to use the naoqi api, you have to edit the configuration file »/etc/naoqi/autoload.ini« on the nao and add the appropriate module. Unfortunately there's currently no list which describes the modules and their functionality.

**WARNING!**: after you're finished with your experiments, you should always revert the module configuration changes! Some modules doesn't work well with our naoth executable and lead to undefined behavior!

In the »autoload.ini« are the modules defined, which should be loaded from the naoqi framework. After changes in the »autoload.ini« you must restart naoqi

```shell
nao stop
nao start
```
> TODO: show/describe an example in python ... (eg. leds)
> TODO: why do we need "pythonbridge"?!
At least you have to add the »pythonbridge« module, so that you can communicate with the naoqi framework. Depending what you want to achieve, you have to add several other modules! ([a list of available modules](./python_nao_modules))
```conf
[extra]
pythonbridge
sensors
leds
infrared
```
After you changed the module configuration and restarted naoqi, you're able to import naoqi and use the api in your python code
```python
import naoqi

# do something interesting
```
Some api references:
* http://doc.aldebaran.com/2-1/naoqi/index.html
* http://doc.aldebaran.com/2-4/naoqi/core/index.html
* http://doc.aldebaran.com/2-1/dev/python/install_guide.html
* http://doc.aldebaran.com/2-1/dev/python/index.html
* http://doc.aldebaran.com/2-1/ref/python-api.html

> TODO: describe, how one can access the nao from his own laptop ...
