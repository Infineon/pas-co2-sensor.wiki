### ModusToolbox PSoC6 Installation

How to work with the ModusToolbox is not covered in this brief section.
Please find all the relevant information about the ModusToolbox toolchain in [this site](https://www.cypress.com/products/modustoolbox-software-environment). 

We start assuming you have an existing ModusToolbox (2.2 or higher) project. Then importing the library to your project should be fairly easy: 


1. Add the library sources to your project. The simplest option is to clone or download the repository desired release and add it anywhere in your local machine. 
Alternatively, a more maintainable way is to follow the ModusToolbox approach. You can then add the git library repository as a dependency under the ```deps``` folder of your project, creating the corresponding ```.mtb``` file. In our case, we can name it ```pas-co2-sensor.mtb```, and add there the repo url:

    ```
    http, something TODO!!
    ```
    
    Then, depending on your ModusToolbox flavour you can clone or retrieve the sources in different ways. For example, by using the Command-line Interface (CLI) approach:

    ```
    $ make getlibs
    ```
    
    Eclipse users might find easier to use the library manager. 
    
    :warning: This is only possible if the library is included in the official ModusToolbox super-manifests. At the moment of writing this documentation this is not the case. Check the ModusToolbox documentation to learn more about it.

2. Add to the ```.cyignore``` file the sources which must be excluded in the build process.
This are some test sources, metadata, and frameworks other than the PSoC6 HAL. Some are simply not relevant, but other can be conflicting for the PSoC6 framework.
At the moment of writing this documentation, only the Arduino framework is available. Any other framework that is not the targeted one, need to be as well excluded.

    ```
    ...

    # PAS CO2 Library
    <path_to_lib>/pas-co2-sensor/test/unit
    <path_to_lib>/pas-co2-sensor/src/framework/arduino
    <path_to_lib>/pas-co2-sensor/src/framework/<other_frameworks>
    <path_to_lib>/pas-co2-sensor/CMakeList.txt

    ...
    ```


3. You are ready to include the library in your project and build successfully.

Find example implementations of these steps in the available [ModusToolbox PSoC6 example projects](PSoC6-Examples).

