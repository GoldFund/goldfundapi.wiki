**Get All Tickers**

24 hour rolling window price change statistics.

**BASE URL**

https://api.goldfund.io

**HTTP REQUEST**

GET /api/v1/ticker/24hr

**Example**

GET /api/v1/ticker/24hr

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
		<td>symbol</td>
		<td>Symbol</td>
	</tr>
	<tr>
		<td>priceChange</td>
		<td>Change price</td>
	</tr>
	<tr>
		<td>priceChangePercent</td>
		<td>Price change percentage</td>
	</tr>
	<tr>
		<td>lastPrice</td>
		<td>The last traded price</td>
	</tr>
	<tr>
		<td>openPrice</td>
		<td>Open price</td>
	</tr>
	<tr>
		<td>lowPrice</td>
		<td>Lowest price</td>
	</tr>
	<tr>
		<td>highPrice</td>
		<td>Highest price</td>
	</tr>
	<tr>
		<td>volume</td>
		<td>24h volume</td>
	</tr>
	<tr>
		<td>pairPrecision</td>
		<td>Pair coin digit</td>
	</tr>
	<tr>
		<td>basePrecision</td>
		<td>Market coin digit</td>
	</tr>
	<tr>
		<td>baseCurrency</td>
		<td>Market currency</td>
	</tr>
	<tr>
		<td>quoteCurrency</td>
		<td>Pair currency</td>
	</tr>
	<tr>
		<td>baseSymbol</td>
		<td>Market symbol</td>
	</tr>
	<tr>
		<td>quoteSymbol</td>
		<td>Pair symbol</td>
	</tr>
</tbody>
</table>
