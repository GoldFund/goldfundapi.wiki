**Get All Price Ticker**

Latest price for a symbol or symbols.

**BASE URL**

https://api.goldfund.io

**HTTP REQUEST**

GET /api/v1/ticker/price

Example
GET https://api.goldfund.io/api/v1/ticker/price?symbol=gfun-aud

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
		<td>NO</td>
		<td></td>
	</tr>
</tbody>
</table>

**Note:-** If the symbol is not sent, prices for all symbols will be returned in an array.
<table>
<thead>
	<tr>
		<th>Field</th>
		<th>Description</th>
	</tr>
</thead>
<tbody>
	<tr>
		<td>symbol</td>
		<td>Symbol</td>
	</tr>
	<tr>
		<td>price</td>
		<td>The last traded price</td>
	</tr>
</tbody>
</table>