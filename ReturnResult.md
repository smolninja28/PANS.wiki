Nearly all PANS functions will return a status based on the ReturnResult enum.  
> This enum is contained with `Core.hpp`.

`enum class ReturnResult`  
`{`  
   `Success,`  
   `InvalidParameters,`  
   `GenericFailure,`  
   `UserAborted`  
`};`  

In most basic cases you can ignore the return result, but you can check for action success by reading it.