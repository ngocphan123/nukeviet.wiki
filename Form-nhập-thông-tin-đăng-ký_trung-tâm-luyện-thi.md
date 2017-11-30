```
<!DOCTYPE html>
<html>
<head>
<style>
.table-ca th, .table-ca td {
border: 1px solid black;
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

<table style="width:100%">
  <caption><h3>Nhập thông tin và sắp xếp ca học cho học sinh</h3></caption>
  <tr>
    <td><label for="email">Ảnh đại diện:</label></td>
    <td><input type="file" class="form-control-file" id="exampleInputFile" aria-describedby="fileHelp"></td>
    <td><label for="email">Họ và tên:</label> <span style="color:red">(*)</span></td>
    <td><input type="password" class="form-control" id="exampleInputPassword1" placeholder="Họ và tên"></td>
  </tr>
  <tr>
   <td><label for="email">Email:</label></td>
    <td><input type="password" class="form-control" id="exampleInputPassword1" placeholder="Email"></td>
    <td><label for="email">Ngày sinh:</label> <span style="color:red">(*)</span></td>
    <td><input class="form-control" id="example-datetime-local-input"></td>
  </tr>
    <tr>
   <td><label for="email">Giới tính:</label></td>
    <td><input class="form-check-input" type="radio" name="gridRadios" id="gridRadios1" value="option1"> Nam
    <input class="form-check-input" type="radio" name="gridRadios" id="gridRadios1" value="option1"> Nữ
    </td>
    <td><label for="email">Lớp:</label></td>
    <td><select class="form-control" id="exampleSelect1">
      <option>6</option>
    </select></td>
  </tr>
  <tr>
   <td><label for="email">Trường:</label></td>
    <td><input type="password" class="form-control" id="exampleInputPassword1" placeholder=""></td>
    <td><label for="email">Họ và tên phụ huynh:</label> <span style="color:red">(*)</span></td>
    <td><input type="password" class="form-control" id="exampleInputPassword1" ></td>
  </tr>
   <tr>
   <td><label for="email">Số điện thoại phụ huynh:</label> <span style="color:red">(*)</span></td>
    <td><input type="password" class="form-control" id="exampleInputPassword1" placeholder="Số điện thoại"></td>
    <td><label for="email">Email phụ huynh:</label> <span style="color:red">(*)</span></td>
    <td><input type="text" class="form-control" id="exampleInputPassword1" placeholder=""></td>
  </tr>
  <tr>
   <td><label for="email">Ngày đăng ký:</label> <span style="color:red">(*)</span></td>
    <td><input type="password" class="form-control" id="exampleInputPassword1" placeholder=""></td>
    <td><label for="email">Môn chuyên dự kiến thi:</label></td>
    <td><input type="text" class="form-control" id="exampleInputPassword1" placeholder=""></td>
  </tr>
  <tr>
   <td><label for="email">Nhập điểm đầu vào:</label></td>
    <td><input type="password" class="form-control" id="exampleInputPassword1" placeholder=""></td>
    <td><label for="email">Môn học đăng ký:</label> <span style="color:red">(*)</span></td>
    <td><select class="form-control" id="exampleSelect1">
      <option>Toán đại</option>
    </select> <br>(Có thể chọn nhiều môn)</td>
  </tr>
</table><br>
<table style="width:100%" class="table-ca">
  <tr>
    <th>STT</th>
    <th>Mã ca</th> 
    <th>Thứ</th>
    <th>Khung giờ</th>
    <th>Tên giáo viên </th> 
    <th>Môn học</th>
    <th>Chọn</th>
  </tr>
  <tr>
    <td>1</td>
    <td>6T01</td>
    <td>2, 3</td>
    <td>7-9</td>
    <td>Phan Thị H</td>
    <td>Toán đại</td>
    <td><input class="form-check-input" type="checkbox"></td>
  </tr>
  <tr>
    <td>2</td>
    <td>6T02</td>
    <td>4,5</td>
    <td>7-9</td>
    <td>Phan Thị K</td>
    <td>Toán đại</td>
    <td><input class="form-check-input" type="checkbox"></td>
  </tr>
  <tr>
    <td>3</td>
    <td>6T03</td>
    <td>6</td>
    <td>7-9</td>
    <td>Trần Thị H</td>
    <td>Toán đại</td>
    <td><input class="form-check-input" type="checkbox"></td>
  </tr>
</table>
<br>
<button type="submit" class="btn btn-primary">Lưu lại</button>
</body>
</html>
