**BASE URL**

https://api.goldfund.io

**HTTP REQUEST**

GET /api/v1/orderbook

**Example**

GET https://api.goldfund.io/api/v1/orderbook?symbol=GFUN-AUD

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
		<td>Default 500; Max 5000</td>
	</tr>
</tbody>
</table>

**RESPONSES**

<table>
<thead>
	<tr>
		<th>Field</th>
		<th>Description</th>
	</tr>
</thead>
<tbody>
	<tr>
		<td>time</td>
		<td>Current time</td>
	</tr>
	<tr>
		<td>bids</td>
		<td>Buy book</td>
	</tr>
	<tr>
		<td>asks</td>
		<td>Sell book</td>
	</tr>
</tbody>
</table>


