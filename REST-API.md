**1. Base URL**

The REST API has endpoints for account and trade management as well as public tickers data.

The base URL is https://ns1.goldfund.io/.

The request URL needs to be determined by BASE and specific endpoint combination.

**2. Endpoint of the Interface**

* For the GET METHOD API, the endpoint needs to contain the query parameters string.

* All requests and responses are application/json content type.

* Unless otherwise stated, all timestamp parameters should be in milliseconds. e.g. 1544657962711

**3. Parameters**

* For the GET, DELETE request, all query parameters need to be included in the request URL. (e.g. api/v1/ticker/price?symbol=ETH-BTC)

* For the POST, PUT request, all query parameters need to be included in the request body with JSON. (e.g. {"symbol":"ETH-BTC"}). Do not include extra spaces in JSON strings.

**4. Errors**

When errors occur, the HTTP error code or system error code will be returned. The body will also contain a message parameter indicating the cause.






**HTTP error status codes**
<table>
<thead>
	<tr>
		<th>Code</th>
		<th>Meaning</th>
	</tr>
</thead>
<tbody>    	
	<tr>
		<td>400</td>
		<td>Bad Request -- Invalid request format.</td>
	</tr>  	
	<tr>
		<td>401</td>
		<td>Unauthorized -- Invalid API Key.</td>
	</tr>  	
	<tr>
		<td>403</td>
		<td>Forbidden -- The request is forbidden.</td>
	</tr>  	
	<tr>
		<td>404</td>
		<td>Not Found -- The specified resource could not be found.</td>
	</tr>  	
	<tr>
		<td>405</td>
		<td>Method Not Allowed -- You tried to access the resource with an invalid method.</td>
	</tr>  	
	<tr>
		<td>500</td>
		<td>Internal Server Error -- We had a problem with our server. Try again later.</td>
	</tr>
</tbody>    	
</table>    	
