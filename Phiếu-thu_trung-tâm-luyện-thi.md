```
<!DOCTYPE html>
<html>
<head>
<style>
.table-ca th, .table-ca td {
border: 1px solid black;
text-align: center;
}
table, th, td {
    border: 0px solid black;
    border-collapse: collapse;
}
th, td {
    padding: 5px;
    text-align: left;
}
</style>
</head>
<body>
<span>Đơn vị: Trung tâm luyện thi</span><br>
<span>Địa chỉ: Hà Nội</span>
<table style="width:100%">
  <caption><h3>PHIẾU THU</h3></caption>
  <tr>
    <td>Họ và tên người nộp tiền:</td>
    <td><input class="form-check-input" type="text" value =""></td>
    <td>Mã học sinh:</td>
    <td><input class="form-check-input" type="text" value =""></td>
  </tr>
  <tr>
    <td>Địa chỉ:</td>
    <td colspan="3"><input class="form-check-input" type="text" value ="" style="width:93%">
  </tr>
  <tr>
    <td>Lý do nộp:</td>
    <td colspan="3"><textarea rows="4" cols="30" style="width:93%">
</textarea></td>
  </tr>
  <tr>
    <td>Số tiền:</td>
    <td colspan="2"><input class="form-check-input" type="text" value ="" style="width:93%">
  </tr>
  <tr>
    <td>Số tiền (Viết bằng chữ):</td>
    <td colspan="3"><input class="form-check-input" type="text" value ="" style="width:93%">
</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td>Ngày 1 tháng 1 năm 2017</td>
  </tr>
  <tr>
    <td></td>
    <td>Người nộp tiền<br><span>(Ký và ghi rõ họ tên)</span></td>
    <td></td>
    <td>Người thu tiền<br><span>(Ký và ghi rõ họ tên)</span></td>
  </tr>
</table><br>
<button type="submit" class="btn btn-primary">In phiếu thu</button> 
</body>
</html>
