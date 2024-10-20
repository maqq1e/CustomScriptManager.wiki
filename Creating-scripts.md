# Format of script

For make addon access to your script you should make sure you make correct format of your script.

    def main(YOUR_PARAMS_NAME): 
        YOUR_VAR = YOUR_PARAMS_NAME["NAME OF VARIABLE"]

        --> your code <--

In your script hierarchy you must have:
- global `main` function
- one parameter in this `main` function even you don't use any of parameters
- If you use any of parameters you should call them by name

# Limitations

## Entry point

There is no requirement for creating all your code inside `main` function. You can freely delegate your script logic by separate functions. But always your entry point must be `main` function.

## Variable name

Usually, you should name all properties of as like any of other variable. But in this addon you can freely use spacing between words in your parameter name. All you need to make sure you call in your script exactly the same name of parameter you set up in addon UI.
 