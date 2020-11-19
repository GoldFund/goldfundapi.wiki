**HTTP REQUEST**

GET /api/v1/trades

**BASE URL**

https://api.goldfund.io

**Example**

GET /api/v1/trades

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
		<td>Default 250; Max 1000</td>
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
		<td>id</td>
		<td>Trade id</td>
	</tr>
	<tr>
		<td>side</td>
		<td>Order type(BUY,SELL)</td>
	</tr>
	<tr>
		<td>price</td>
		<td>Trade price</td>
	</tr>
	<tr>
		<td>amount</td>
		<td>Trade amount</td>
	</tr>
	<tr>
		<td>time</td>
		<td>Trade time</td>
	</tr>
</tbody>
</table>
