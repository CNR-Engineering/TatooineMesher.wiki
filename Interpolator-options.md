
<table>
<tr>
<th><code>--interp_values</code></th>
<th>Lateral (= crosswise)</th>
<th>Longitudinal</th>
</tr>
<tr>
<th colspan="3">Two Consecutive 1D interpolators</th>
</tr>
<tr>
<td><code>LINEAR</code></td>
<td>linear (degree 1)</td>
<td rowspan="5">linear (degree 1)</td>
</tr>
<tr>
<td><code>B-SPLINE</code></td>
<td>B-spline (degree 3)</td>
</tr>
<tr>
<td><code>AKIMA</code></td>
<td>B-spline (degree 3)</td>
</tr>
<tr>
<td><code>PCHIP</code></td>
<td>Piecewise Cubic Hermite Interpolating Polynomial (degree 3)</td>
</tr>
<tr>
<td><code>CUBIC_SPLINE</code></td>
<td>Cubic spline (degree 3)</td>
</tr>
<tr>
<th colspan="3">Global 2D interpolator</th>
</tr>
<tr>
<td><code>BILINEAR</code></td>
<td colspan="2">bilinear (2x degree 1)</td>
</tr>
<tr>
<td><code>BICUBIC</code></td>
<td colspan="2">bilinear (2x degree 3)</td>
</tr>
<tr>
<td><code>BIVARIATE_SPLINE</code> (not checked)</td>
<td colspan="2">Smooth bivariate spline approximation (2x degree 3)</td>
</tr>
</table>
