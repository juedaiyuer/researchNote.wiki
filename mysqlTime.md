# mysql时间类型 #


<tbody>
<tr style="background-color: #433bc3;">
<td align="center"><span style="color: #ffffff; font-size: 13px;">日期时间类型</span></td>
<td align="center"><span style="color: #ffffff; font-size: 13px;">占用空间</span></td>
<td align="center"><span style="color: #ffffff; font-size: 13px;">日期格式</span></td>
<td align="center"><span style="color: #ffffff; font-size: 13px;">最小值</span></td>
<td align="center"><span style="color: #ffffff; font-size: 13px;">最大值</span></td>
<td align="center"><span style="color: #ffffff; font-size: 13px;">零值表示</span></td>
</tr>
<tr valign="middle" align="center">
<td><span style="font-size: 13px;">&nbsp;DATETIME</span></td>
<td><span style="font-size: 13px;">&nbsp;8 bytes</span></td>
<td><span style="font-size: 13px;">&nbsp;YYYY-MM-DD HH:MM:SS<br></span></td>
<td><span style="font-size: 13px;">&nbsp;1000-01-01 00:00:00<br></span></td>
<td><span style="font-size: 13px;">9999-12-31 23:59:59 <br></span></td>
<td><span style="font-size: 13px;">0000-00-00 00:00:00</span></td>






</tr>
<tr valign="middle" align="center">
<td><span style="font-size: 13px;">&nbsp;TIMESTAMP</span></td>
<td><span style="font-size: 13px;">&nbsp;4 bytes</span></td>
<td><span style="font-size: 13px;">&nbsp;<span style="font-size: 13px;">YYYY-MM-DD HH:MM:SS</span></span></td>
<td><span style="font-size: 13px;">&nbsp;19700101080001<br></span></td>
<td><span style="font-size: 13px;">2038 年的某个时刻<br></span></td>
<td><span style="font-size: 13px;">00000000000000</span></td>






</tr>
<tr valign="middle" align="center">
<td><span style="font-size: 13px;">&nbsp;DATE</span></td>
<td><span style="font-size: 13px;">&nbsp;4 bytes<br></span></td>
<td><span style="font-size: 13px;">&nbsp;YYYY-MM-DD</span></td>
<td><span style="font-size: 13px;">1000-01-01 <br></span></td>
<td><span style="font-size: 13px;">9999-12-31 <br></span></td>
<td><span style="font-size: 13px;">0000-00-00</span></td>






</tr>
<tr valign="middle" align="center">
<td><span style="font-size: 13px;">&nbsp;TIME</span></td>
<td><span style="font-size: 13px;">&nbsp;3 bytes<br></span></td>
<td><span style="font-size: 13px;">&nbsp;HH:MM:SS</span></td>
<td><span style="font-size: 13px;">&nbsp;-838:59:59</span></td>
<td><span style="font-size: 13px;">838:59:59 <br></span></td>
<td><span style="font-size: 13px;">00:00:00</span></td>






</tr>
<tr valign="middle" align="center">
<td><span style="font-size: 13px;">&nbsp;YEAR</span></td>
<td><span style="font-size: 13px;">&nbsp;1 bytes<br></span></td>
<td><span style="font-size: 13px;">&nbsp;YYYY</span></td>
<td><span style="font-size: 13px;">1901 <br></span></td>
<td><span style="font-size: 13px;">2155 <br></span></td>
<td><span style="font-size: 13px;">0000</span></td>






</tr>






</tbody>









## source ##

- [Mysql 建表时，日期时间类型选择](http://www.cnblogs.com/Jie-Jack/p/3793304.html)
