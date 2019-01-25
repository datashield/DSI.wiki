Description of the DataSHIELD API that has been historically implemented during the BioSHaRE project. The methods are based on [S3 classes](http://adv-r.had.co.nz/S3.html) with a mix of Opal specific implementation.

## Connection Methods

Set-up/destroy the remote DataSHIELD R environment through the data repository servers.

 Methods | Description 
 ------- | -----------
`datashield.login` | Authenticate user against a list of data repositories. Optionally, perform a data assignment right after the authentication has occurred.
`datashield.logout` | Release any data repository resources, including the remote DataSHIELD R session.

## Operation Methods

For performing operations in the remote DataSHIELD R session. When a R expression is executed (aggregation or assignent) it MUST be an authorized one, i.e. the function call is one of the functions declared by the DataSHIELD server-side R packages.

 Methods | Description 
 ------- | -----------
`datashield.aggregate` | Aggregates the expression result using the specified aggregation method.
`datashield.assign`    | Assign a dataset, a vector or the result of a R expression to a R symbol.
`datashield.symbols`   | Get the list of R symbols.
`datashield.rm`        | Remove a symbol.

## Administration Methods

For managing the DataSHIELD packages installed in the data repository. Do we need them in the API?

## Other Methods

`getOpals()` is a function that is used to discover the Opal object that are living in the Global Environment of the client-side R session. Very restrictive implementation, to be replaced by a more generic one.
