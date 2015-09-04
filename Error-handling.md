# Error handling
To return errors from your controller into our application view just do: 

`flash[:type] ="ERROR MESSAGE"`

## Error types
There are several types of errors or notices etc. you can use.
* `success`, will generate a green success message box
* `notice`, will give you a blue notice box
* `warning`, generates a yellow warning box
* `error`, will show a red error box