Kline/candlestick bars for a symbol. Klines are uniquely identified by their open time.

**HTTP REQUEST**

GET /api/v1/klines

**BASE URL**

https://api.goldfund.io

**Example**

GET /api/v1/klines

**Parameters**

<table>
<thead>
	<tr>
		<th>Field</th>
		<th>Type</th>
		<th>Mandatory</th>
		<th>Description</th>
	</tr>
</thead>
<tbody>
	<tr>
		<td>symbol</td>
		<td>String</td>
		<td>Yes</td>
		<td>Symbol</td>
	</tr>
	<tr>
		<td>limit</td>
		<td>Number</td>
		<td>No</td>
		<td>Default 500; Max 1000</td>
	</tr>
	<tr>
		<td>interval</td>
		<td>String</td>
		<td>Yes</td>
		<td>1m,5m,15m,30m,1h,4h,1d</td>
	</tr>
</tbody>
</table>
