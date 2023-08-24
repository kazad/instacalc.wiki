Full command and operator reference

<style>
	.reference td,
	.reference th {
		padding: 5px 5px 10px 5px;
		vertical-align: top;
	}

	.reference-result {
		color: var(--calc-result-color);
	}

	.reference-comment {
		color: var(--calc-comment-color);
	}

	.reference-bold {
		font-weight: bold;
	}
</style>


<table width="100%" cellspacing="0" bordercolor="#cccccc" class="reference">
	<tr>
		<td height="25" colspan=3><strong><a
					href="https://instacalc.com/?d=&c=MiArIDJ8KDMgKiA1KSAvIDJ8c3FydCg5KXw1XjJ8NSV8MTAwICogMTclfDIwICsgNTAlfDMuMyBrfDIwMCBtaWxsaW9ufDYuNiBiaWxsaW9ufDEuMjM0ZTN8MWUtM3wkNSAvIDN8MzAgKyA0MCAvL25ldyB0b3RhbHx4ID0gMyAvLyBoaWRkZW4gcm93fHx8&s=sssssssssssssshsss&v=0.9"
					target="blank">Basic Commands (click for demo)</a></strong>
		</td>
	</tr>
	<tr>
		<td width="32%" height="25" class="reference-topic">Arithmetic<br>
			<code>+ - * x /</code>
		</td>
		<td width="35%" class="reference-example">2 + 2 - 3<br>
			(3 * 5) / 2</td>
		<td width="33%" class="reference-result">1<br>
			7.5</td>
	</tr>
	<tr>
		<td height="20" class="reference-topic">Roots &amp; powers
		</td>
		<td class="reference-example">sqrt(9)<br>
			5^2
		</td>
		<td class="reference-result">3<br>
			25</td>
	</tr>
	<tr>
		<td height="20" class="reference-topic">Percent</td>
		<td class="reference-example">5%<br>
			17% of 200<br />
			17% off 200<br />
			20 + 50%
		</td>
		<td class="reference-result">0.05<br>
			34<br>
			166<br>
			30
		</td>
	</tr>
	<tr>
		<td height="49" class="reference-topic">Number shortcuts<br>
			(k, M, b, t)</td>
		<td class="reference-example">3.3k<br>
			200 million<br>
			6.6b
		</td>
		<td class="reference-result">3,300<br>
			200,000,000<br>
			6,600,000,000
		</td>
	</tr>
	<tr>
		<td height="20" class="reference-topic">Scientific notation</td>
		<td class="reference-example">1.234e3<br>
			1e-3</td>
		<td class="reference-result">1,234<br>
			0.001</td>
	</tr>
	<tr>
		<td colspan="3"><a
				href="https://instacalc.com/?d=&c=eCA9IDl8eSA9IHggKyAzfHNxcnQoeCl8eCArIHl8cjF8cjJ8c3VtKHIxOnIzKXxhdmVyYWdlKHIxOnIzKXx8fHw&s=ssssssssssss&v=0.9"
				target="blank"><strong>Variables &amp; Rows</strong></td>
	</tr>
	<tr>
		<td class="reference-topic">Using variables</td>
		<td class="reference-example">x = 9<br>
			y = x + 3<br>
		<td class="reference-result">9<br>
			12<br>
	</tr>
	<tr>
		<td class="reference-topic">Using rows</td>
		<td class="reference-example">r1<br>
			r2<br>
			r3<br>
			sum(r1:r3)<br>
			average(r1:r3)<br>
			max(r1:r3)<br>
			min(r1:r3)
		</td>
		<td class="reference-result">9<br>
			12<br>
			3<br>
			24<br>
			8<br>
			12<br>
			3
		</td>
	</tr>
	<td colspan="3"><a
			href="https://instacalc.com/?d=&c=cmFuZG9tfHJhbmRvbSgxMCl8cm91bmQoMy41MSl8cm91bmR1cCgzLjAxKXxyb3VuZGRvd24oMy45OSl8YWJzKC0yKXwzIQ&s=sssssss&v=0.9"
			target="blank"><strong>Unit Conversions</strong></a></td>
	</tr>
	<tr>
		<td colspan="3"><span class="reference-bold">Convert units (to, into, as, <code>-></code>):</span> <br />
			15 feet into inches = <span class="reference-result"> 180</span> <span
				class="reference-comment">inches</span> <br />
			<br />
			<span class="reference-bold">Unit rates (<code>/</code>, per, every, until)</span> <br />
			15 miles/hour into feet/second = <span class="reference-result">22</span> <span
				class="reference-comment">feet/second</span><br />
			15 pounds per year in pounds per month = <span class="reference-result">1.25</span> <span
				class="reference-comment">
				pounds/month</span><br />
			<br />

			<span class="reference-bold">Custom units (rates, plurals)</span> <br />
			15 sales/day in minutes per sale = <span class="reference-result">96</span> <span class="reference-comment">
				minutes/sale</span><br />

			15 sales/day in minutes until 5 sales = <span class="reference-result">480</span> <span
				class="reference-comment">
				minutes/5 sales</span><br />
			<br />

			<span class="reference-bold">Autoconversion (<code>@</code>, at, using, with, for)</span> <br />
			15 mph @ 10 hours = <span class="reference-result">150</span> <span class="reference-comment">
				miles</span><br />
			15 mph @ 100 miles = <span class="reference-result">6.667</span> <span class="reference-comment">
				hours</span><br />
			150 dollars/sale @ 10 sales/day @ 10 days = <span class="reference-result">15,0000</span> <span
				class="reference-comment">
				dollars</span><br />

			150 dollars/sale @ 10 sales/day @ 750 dollars = <span class="reference-result">0.5</span> <span
				class="reference-comment">
				day</span><br />
			<br />

			<span class="reference-bold">Implied Conversion <br /></span>
			15 mph in min = <span class="reference-result">0.25</span> <span class="reference-comment">
				miles/min</span><br />
			15 mph in /min = <span class="reference-result">0.25</span> <span class="reference-comment">
				miles/min</span><br />
			15 mph in km = <span class="reference-result">24.1</span> <span class="reference-comment">
				km/hour</span><br />

	</tr>
	<tr>
		<td colspan="3">
			<span class="reference-bold">SI Unit Support</span><br />
			SI units and prefixes (m, s, kg, newton, Pa, kWh...)<br />
			<span class="reference-input">10 N -> base</span> = <span class="reference-result">10</span> <span
				class="reference-comment">kg m/s^2</span> (SI base unit)
			<br />
			<span class="reference-input">10 kg m/s^2</span> = <span class="reference-result">10</span> <span
				class="reference-comment">newton</span> (automatically simplified)
			<br />
		</td>
	</tr>

	<tr>
		<td colspan="3">
			<span class="reference-bold">Weight:</span>
			oz, lb, g, kg, ug (microgram), ton<br />
			<span class="reference-input">150 lbs in kg</span> = <span class="reference-result">68.038</span> <span
				class="reference-comment"> kg</span>
		</td>
	</tr>
	<tr>
		<td colspan="3">
			<span class="reference-bold">Length:</span>
			mile, yard (yd), foot (ft), inch (in), knot, span, league, metric (km, m...)<br />
			<span class="reference-input">15 feet in inches</span> = <span class="reference-result">180 </span> <span
				class="reference-comment">inches</span>
		</td>
	</tr>
	<tr>
		<td colspan="3">
			<span class="reference-bold">Area (square, ^2):</span>
			acre, square mile, yd^2, in^2, cm^2<br />
			<span class="reference-input">2 acres in m^2</span> = <span class="reference-result">8093.712</span> <span
				class="reference-comment">m^2</span>
		</td>
	</tr>
	<tr>
		<td colspan="3">
			<span class="reference-bold">Volume (cubic, ^3):</span>
			gallon (gal), quart (qt), pint (pt), cup (cp), fl oz, tbsp, tsp, cubic inch, ft^3, L, mL, cm^3, cc<br />
			<span class="reference-input">1500 cc in cubic inches</span> = <span class="reference-result">91.53 </span>
			<span class="reference-comment">cubic inches</span>
		</td>
	</tr>
	<tr>
		<td colspan="3">
			<span class="reference-bold">Time:</span>
			second (s/sec), minute (min), hour (hr), day, month, year, decade, century<br />
			<span class="reference-input">3 days in minutes</span> = <span class="reference-result">4320 </span> <span
				class="reference-comment">minutes</span>
		</td>
	</tr>
	<tr>
		<td colspan="3">
			<span class="reference-bold">Currency (3-letter code):</span>
			USD, CAD, AUD, CNY, EUR, JPY, BRL, GBP, IRL, CNY, MXN, HKD...<br /> <span class="reference-input">15 USD in
				EUR</span> = <span class="reference-result">12.69...</span> <span class="reference-comment">EUR</span>
			(updated weekly)
		</td>
	</tr>
	<tr>
		<td colspan="3">
			<span class="reference-bold">Stock price lookup: STOCK(symbol)</span>
			<br />
			<span class="reference-input">STOCK(AAPL)</span> = <span class="reference-result">210.53</span> (last
			closing price)
		</td>
	</tr>
	<tr>
		<td colspan="3">
			<span class="reference-bold">Construction</span>
			<br />
			<span class="reference-input">3' 4" x 2</span> = <span class="reference-result">6' 8"</span> (tape measure)
			<br />


		</td>
	</tr>
	<tr>
		<td height="25" colspan=3><strong><a
					href="https://instacalc.com/?d=&c=MiArIDJ8KDMgKiA1KSAvIDJ8c3FydCg5KXw1XjJ8NSV8MTAwICogMTclfDIwICsgNTAlfDMuMyBrfDIwMCBtaWxsaW9ufDYuNiBiaWxsaW9ufDEuMjM0ZTN8MWUtM3wkNSAvIDN8MzAgKyA0MCAvL25ldyB0b3RhbHx4ID0gMyAvLyBoaWRkZW4gcm93fHx8&s=sssssssssssssshsss&v=0.9"
					target="blank">Formatting Cells</a></strong>
		</td>
	</tr>
	<tr>
		<td class="reference-topic">Currency formatting</td>
		<td class="reference-example">$5<br>
			$5 / 3</td>
		<td class="reference-result">$5.00<br>
			$1.67</td>
	</tr>
	<tr>
		<td height="34" class="reference-topic">Add comment<br />
			(text to ignore)
		</td>
		<td class="reference-example">30 + 40 // new total</td>
		<td class="reference-result">70 <span class="reference-comment">new total</span></td>
	</tr>
	<tr>
		<td class="reference-topic">Expand/collapse row</td>
		<td colspan=2 class="reference-example">Click result to toggle row<br />
		</td>
	</tr>
	<tr>
		<td class="reference-topic">Insert/remove row</td>
		<td colspan=2 class="reference-example">Hover row label (&quot;R1&quot;) to display row options
		</td>
	</tr>

	<tr>
		<td height="25" colspan=3><strong><a href="" target="blank">Row display format</a> (as, to, into,
				<code>-></code>)</strong>
		</td>
	</tr>
	<tr>
		<td colspan="2">0x123 as decimal</td>
		<td class="reference-result">291</td>
	</tr>
	<tr>
		<td colspan="2">.15 as percent</td>
		<td class="reference-result">15%</td>
	</tr>
	<tr>
		<td colspan="2">.15 as fraction</td>
		<td class="reference-result">3/20</td>
	</tr>
	<tr>
		<td colspan="2">15000 as money</td>
		<td class="reference-result">15K</td>
	</tr>
	<tr>
		<td colspan="2">15000 as scientific</td>
		<td class="reference-result">1.5e4</td>
	</tr>
	<tr>
		<td colspan="2">15000 as engineering</td>
		<td class="reference-result">15e3</td>
	</tr>
	<tr>
		<td colspan="2">3.5 inches as tape measure</td>
		<td class="reference-result">3 1/2"</td>
	</tr>
	<tr>
		<td colspan="2">100 as hex</td>
		<td class="reference-result">0x0064</td>
	</tr>
	<tr>
		<td colspan="2">100 as bin</td>
		<td class="reference-result">
			0b01100100</td>
	</tr>
	<tr>
		<td colspan="2">100 cm as value</td>
		<td class="reference-result">
			100</td>
	</tr>
	<tr>
		<td colspan="2">100 cm as unit</td>
		<td class="reference-result">
			1 cm</td>
	</tr>

	<tr>
		<td colspan="3"><a
				href="https://instacalc.com/?d=&c=cmFuZG9tfHJhbmRvbSgxMCl8cm91bmQoMy41MSl8cm91bmR1cCgzLjAxKXxyb3VuZGRvd24oMy45OSl8YWJzKC0yKXwzIQ&s=sssssss&v=0.9"
				target="blank"><strong>Other Number Commands</strong></a></td>
	</tr>
	<tr>
		<td class="reference-topic">Random numbers</td>
		<td class="reference-example">random<br>
			random(10)</td>
		<td class="reference-result">0.434... <span class="reference-comment">(from 0...1)</span><br>
			7 <span class="reference-comment">(from 1...10)</span></td>
	</tr>
	<tr>
		<td class="reference-topic">Rounding</td>
		<td class="reference-example">round(3.51)<br>
			roundup(3.01)<br>
			rounddown(3.99)</td>
		<td class="reference-result">4<br>
			4<br>
			3</td>
	</tr>
	<tr>
		<td class="reference-topic">Absolute value</td>
		<td class="reference-example">abs(-2)</td>
		<td class="reference-result">2</td>
	</tr>
	<tr>
		<td class="reference-topic">Factorial</td>
		<td class="reference-example">3!</td>
		<td class="reference-result">6</td>
	</tr>
	<tr>
		<td colspan="3"><a
				href="https://instacalc.com/?d=&c=UEl8RXwzMHwzMCBkZWd8UEkgcmFkfHNpbigzMCl8c2luKFBJLzQgcmFkKXxleHAoMil8RV4yfGxuKDIpfGxvZygyKXw&s=ssssssssssss&v=0.9"
				target="blank"><strong>Trigonometry &amp; Logarithms</strong></a></td>
	</tr>
	<tr>
		<td class="reference-topic">Constants</td>
		<td class="reference-example">PI<br>
			E</td>
		<td class="reference-result">3.14159...<br>
			2.71828...

		</td>
	</tr>
	<tr>
		<td class="reference-topic">Radians
			(default degrees)</td>
		<td class="reference-example">30<br>
			30 deg<br>
			PI rad</td>
		<td class="reference-result">30<br>
			30<br>
			180</td>
	</tr>
	<tr>
		<td height="20" class="reference-topic">sin, cos, tan<br>
			sinh, asin, etc.</td>
		<td class="reference-example">sin(30)<br>
			sin(PI/4 rad)</td>
		<td class="reference-result">0.5<br>
			0.707...</td>
	</tr>
	<tr>
		<td class="reference-topic">e^x, ln, log<br>
		</td>
		<td class="reference-example">exp(2)<br>
			E^2<br>
			ln(2)<br>
			log(2) // base 10 <br>
			log_2(8) </td>
		<td class="reference-result">7.389...<br>
			7.389...<br>
			0.693...<br>
			0.301...<br>
			3<br>
		</td>
	</tr>
	<tr>
		<td colspan="3"><a
				href="https://instacalc.com/?d=&c=MWtifDEwIGdiIC8gNW1ifDEuNSBtYnBzfHRpbWUoOTApfHRpbWUoMWdiIC8gMS41IG1icHMpfHw&s=sssssss&v=0.9"
				target="blank">
				<strong>Computer Units</strong></a>
		</td>
	</tr>
	<tr>
		<td class="reference-topic">File sizes (bytes)<br>
			(kb, mb, gb, tb, pb)</td>
		<td class="reference-example">1kb<br>
			10 gb / 5mb<br>

		</td>
		<td class="reference-result">1024<br>
			2048</td>
	</tr>
	<tr>
		<td class="reference-topic">Bandwidth (bits/sec)<br>
			(kbps, mpbs, gbps)</td>
		<td class="reference-example">1.5 mbps</td>
		<td class="reference-result">1,500,000 <span class="reference-comment">(as bits/sec)
			</span></td>
	</tr>
	<tr>
		<td height="20" class="reference-topic">Time<br>
		</td>
		<td class="reference-example">time(90)<br>
			time(1gb / 1.5mbps)</td>
		<td class="reference-result">1m 30.00s<br>
			1h 31m 1.333s </td>
	</tr>
	<tr>
		<td colspan="3"><a
				href="https://instacalc.com/?d=&c=MGIxMDAxfDBvNTY3fDB4ZmVmZnxiaW4oOSl8b2N0KDM3NSl8aGV4KDY1Mjc5KXw&s=sssssss&v=0.9"
				target="blank"><strong>Base Conversion</strong></a></td>
	</tr>
	<tr>
		<td height="56" class="reference-topic">Into decimal</td>
		<td class="reference-example">0b1001 as decimal<br>
			0o567 as dec<br>
			0xfeff as dec
		</td>
		<td class="reference-result">9<br>
			375<br>
			65,279</td>
	</tr>
	<tr>
		<td height="56" class="reference-topic">From decimal</td>
		<td class="reference-example">9 as binary<br>
			oct(375)<br>
			hex(65,279)</td>
		<td class="reference-result">0b00001001<br>
			0o567<br>
			0xfeff </td>
	</tr>
	<tr>
		<td colspan="3"><a
				href="https://instacalc.com/?d=&c=YmluKGEgPSAzKXxiaW4oYiA9IDUpfGEgYW5kIGJ8YmluKGEgYW5kIGIpfGEgb3IgYnxhIHhvciBifG5vdCBhfDIgKiAyID4gM3x4ID0gM3wyICogMiA*IHh8aWYgKDMgPiAyKXsiYmlnZ2VyIn0gZWxzZSB7InNtYWxsZXIgb3IgZXF1YWwifXx4ID0gM3wrK3h8eCArPSAzfHx8&s=sssssssssssssssss&v=0.9"
				target="blank"><strong>Programming</strong></a></td>
	</tr>
	<tr>
		<td height="110" class="reference-topic">Binary operators<br>
			(and or xor not)

		</td>
		<td class="reference-example">bin(a = 3)<br>
			bin(b = 5)<br>
			a and b<br>
			bin(a and b)
			<br>
			a or b<br>
			a xor b<br>
			not a
		</td>
		<td class="reference-result">0b00000011<br>
			0b00000101<br>
			1<br>
			0b00000001 <br>
			7<br>
			6<br>
			-4 <span class="reference-comment">(two's complement)</span></td>
	</tr>
	<tr>
		<td height="20" class="reference-topic">Logical operators<br>
			(&gt; &gt;= == &lt;= &lt;)</td>
		<td class="reference-example">2 * 2 &gt; 3<br>
			x == 3<br>
			2 * 2 &gt; x <br></td>
		<td class="reference-result">true<br>
			true<br>
			true

		</td>
	</tr>
	<tr>
		<td class="reference-topic">Conditional statements</td>
		<td class="reference-example">if (3 &gt; 2){&quot;bigger&quot;} else {&quot;smaller or equal&quot;}</td>
		<td class="reference-result">bigger</td>
	</tr>
	<tr>
		<td class="reference-topic">Shorthand</td>
		<td class="reference-example">x = 3<br>
			++x<br>
			x += 3
		</td>
		<td class="reference-result">3<br>
			4<br>
			7</td>
	</tr>
	<tr>
		<td colspan="3"><strong><a target="_blank" href="https://instacalc.com/56788">Excel Financial
					Functions</a></strong></td>
	</tr>
	<tr>

		<td>Loan payment</td>
		<td colspan="2">PMT(rate, nper, pv, [fv (optional)], [type])</td>
	</tr>
	<tr>

		<td>Interest payment</td>
		<td colspan="2">IPMT(rate, per, nper, pv, [fv (optional)], [type])</td>
	</tr>
	<tr>

		<td>Principal payment</td>
		<td colspan="2">PPMT(rate, per, nper, pv, [fv (optional)], [type])</td>
	</tr>
	<tr>

		<td>Interest payment (specific period)</td>
		<td colspan="2">ISPMT(rate, per, nper, pv)</td>
	</tr>
	<tr>

		<td>Present value</td>
		<td colspan="2">PV(rate, nper, pmt, [fv (optional)], [type])</td>
	</tr>
	<tr>

		<td>Future value</td>
		<td colspan="2">FV(rate, nper, pmt, [pv (optional)], [type])</td>
	</tr>
	<tr>

		<td>Internal rate of return</td>
		<td colspan="2">IRR(values, [guess (optional)])</td>
	</tr>
	<tr>

		<td>Net present value</td>
		<td colspan="2">NPV(rate, r1:r5) or NPV(rate, val1, val2...)</td>
	</tr>
	<tr>

		<td>Interest rate per period (annuity)</td>
		<td colspan="2">RATE(nper, pmt, pv, [fv (optional)], [type], [guess])</td>
	</tr>
	<tr>

		<td>Number of periods (annuity)</td>
		<td colspan="2">NPER(rate, pmt, pv, [fv (optional)], [type])</td>
	</tr>
	<tr>

		<td>Interest rate per period (annuity)</td>
		<td colspan="2">RRI(nper, pv, fv)</td>
	</tr>
	<tr>

		<td>Number of periods (annuity)</td>
		<td colspan="2">PDURATION(rate, pv, fv)</td>
	</tr>

	<tr>
		<td colspan="3"><strong><a target="_blank" href="https://instacalc.com/56789">Excel Statistical
					Functions</a></strong></td>
	</tr>
	<tr>
		<td class="reference-topic">Variance / var</td>
		<td colspan="2">var(r1:r3) or var(x, y, ...)</td>
	</tr>
	<tr>
		<td class="reference-topic">Standard Deviation</td>
		<td colspan="2">stddev(r1:r3) or stddev(x, y, ...)</td>
	</tr>
	<tr>
		<td class="reference-topic">Range</td>
		<td colspan="2">range(r1:r3) or range(x, y, ...)</td>
	</tr>
	<tr>
		<td class="reference-topic">Count</td>
		<td colspan="2">count(r1:r3) or count(x, y, ...)</td>
	</tr>
	<tr>
		<td class="reference-topic">Mean/median/mode</td>
		<td colspan="2">mean(r1:r3) or mean(x, y, ...)</td>
	</tr>
	<tr>
		<td class="reference-topic">Percentile</td>
		<td colspan="2">percentile(r1:r3, p) or percentile(x, y, ..., p)</td>
	</tr>
	<tr>
		<td class="reference-topic">Combination</td>
		<td colspan="2">combin(n, k) or combination(n, k)</td>
	</tr>
	<tr>
		<td class="reference-topic">Permutation</td>
		<td colspan="2">permut(n, k) or permutation(n, k)</td>
	</tr>

	<tr>
		<td colspan="3"><strong><a target="_blank" href="https://instacalc.com/56747">Date/Time</a></strong></td>
	</tr>
	<tr>
		<td class="reference-topic">now</td>
		<td colspan="2">current date and time</td>
	</tr>
	<tr>
		<td class="reference-topic">today</td>
		<td colspan="2">current day (also: tomorrow, yesterday)</td>
	</tr>
	<tr>
		<td class="reference-topic">1/1/90</td>
		<td colspan="2">specific date</td>
	</tr>
	<tr>
		<td class="reference-topic">1/1/90 + 200 days</td>
		<td colspan="2" class="reference-result">Fri, Jul 20, 1990</td>
	</tr>
	<tr>
		<td class="reference-topic">8pm PST in EST</td>
		<td colspan="2" class="reference-result">11pm EDT (timezone conversion)</td>
	</tr>
	<tr>
		<td class="reference-topic">Dec 31 - today</td>
		<td colspan="2">Days between now and end of year</td>
	</tr>
	<tr>
		<td>
			<span class="reference-input">3h 15m</span>
		</td>
		<td>
			<span class="reference-result">3h 15m</span> (timespan)
		</td>
	</tr>
	<tr>
		<td>
			<span class="reference-input">3:15</span>
		</td>
		<td>
			<span class="reference-result">3h 15m</span> (hh:mm)
		</td>
	</tr>
	<tr>
		<td>
			<span class="reference-input">00:3:15</span>
		</td>
		<td>
			<span class="reference-result">3m 15s</span> (hh:mm:ss)
		</td>
	</tr>
</table>


