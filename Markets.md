**Get All Markets**

Market statistics.

**BASE URL**

https://api.goldfund.io

**HTTP REQUEST**

GET /api/v1/markets

**Example**

GET /api/v1/markets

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
		<td>market</td>
		<td>String</td>
		<td>NO</td>
		<td></td>
	</tr>
</tbody>
</table>

**Note:-** If the market isnot sent, prices for all markets will be returned in an array.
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
		<td>Market id</td>
	</tr>
	<tr>
		<td>symbol</td>
		<td>Symbol</td>
	</tr>
	<tr>
		<td>name</td>
		<td>Market name</td>
	</tr>
	<tr>
		<td>basePrecision</td>
		<td>Coin digit</td>
	</tr>
	<tr>
		<td>status</td>
		<td>Market coin trade status</td>
	</tr>
	<tr>
		<td>icon</td>
		<td>Icon</td>
	</tr>
</tbody>
</table>