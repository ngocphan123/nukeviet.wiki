```css<!-- BEGIN: main -->
<style type="text/css" media="print" >
@page { margin: 2cm } 
#print{
  padding: 10px;
  background: #FFFFFF !important ;
}
.text-danger {
    display: none !important;
}
    .css-plaintext {
    text-align: center;
    background-color: rgb(0, 51, 102)!important;
    font-size: 20px;
    margin-top: 40px;
    padding-top: 20px;
    padding-bottom: 20px;
    }
    .css-plaintext label {
     color: #fff !important;
    }
    .css-control>p {
    font-size: 11px !important;
    color: #999 !important;
    }
    .body-form {
   /* padding-top:10px;*/
    }
    .body-form label {
    font-weight: bold;
    }
    .center-plaintext {
    text-align: center;
    }
    .body-form .btn {
    display: none;
}
.css-control {
    font-size: 14px; 
}
div[data-type="file"] {
    height: 110px;
}
div[data-type="number"] {
    height: 100px;
}
div[data-type="radio"]{
    height: 120px;
}
.css-control .form-control {
    box-shadow: none;
    border-color: #a6a6a6 !important;
    background-color: whitesmoke !important;
}
input[type=radio]:checked:before {
    background-color: #1e8cbe !important;
}
input[type="text"], input[type="email"], input[type="search"], input[type="password"], input[type="number"], textarea {
    -moz-box-shadow: none;
    -webkit-box-shadow: none;
    box-shadow: none;
    -moz-border-radius: 0px;
    -webkit-border-radius: 0px;
    border-radius: 0px;
    -moz-transition: 0.3s;
    -o-transition: 0.3s;
    -webkit-transition: 0.3s;
    transition: 0.3s;
    background-color: whitesmoke;
    border: 2px solid #c5c5c5 !important;
    font-size: 12px;
    min-height: 40px;
    padding: 10px 9px 9px 9px;
    width: 100%;
}
.form-control {
    display: block;
    width: 100%;
    height: 34px;
    padding: 6px 12px;
    font-size: 14px;
    line-height: 1.42857143;
    color: #555 !important;
    background-color: #fff !important;
    background-image: none;
    border: 1px solid #ccc;
    border-radius: 4px;
    -webkit-box-shadow: inset 0 1px 1px rgba(0, 0, 0, .075)!important;
    box-shadow: inset 0 1px 1px rgba(0, 0, 0, .075)!important;
    -webkit-transition: border-color ease-in-out .15s, box-shadow ease-in-out .15s;
    transition: border-color ease-in-out .15s, box-shadow ease-in-out .15s;
}
input[type="checkbox"], input[type="radio"] {
    border-width: 1px;
    border-style: solid;
    border-color: #aaaaaa!important;
    clear: none;
    cursor: pointer;
    display: inline-block;
    height: 16px;
    margin: 3px 4px 0 0;
    outline: 0;
    padding: 0 !important;
    text-align: center;
    vertical-align: middle;
    width: 16px;
    min-width: 16px;
    -webkit-box-sizing: border-box;
    box-sizing: border-box;
    color: #707070!important;
    -webkit-box-shadow: inset 0 1px 2px rgba(0,0,0,.1)!important;
    -moz-box-shadow: inset 0 1px 2px rgba(0,0,0,.1)!important;
    box-shadow: inset 0 1px 2px rgba(0,0,0,.1)!important;
}
input[type=radio] {
    border-radius: 50%;
    margin-right: 4px;
    line-height: inherit;
}
    body {
    background-color: #f0f5e1 !important;
    font-family: "Times New Roman", Times, serif !important;
    }


</style>
<div id="print">
	<div class="text-center m-bottom">
		<h1>{FORM_INFO.title}</h1>
		<span class="hidden-print"><em class="fa fa-print">&nbsp;</em><a href="#" title="{LANG.report_print}" onclick="window.print(); return false;">{LANG.report_print}</a></span>
	</div>
    <div class="col-md-24 body-form">
   <!-- BEGIN: loop -->
    <div <!-- BEGIN: showidpage -->id="page-{PAGE}"<!-- END: showidpage --> class="question_row <!-- BEGIN: display_one_column -->col-xs-24 col-sm-24 col-md-24<!-- END: display_one_column --><!-- BEGIN: display_two_column -->col-xs-12 col-sm-12 col-md-12<!-- END: display_two_column -->" style="padding-left: 0px;" data-page="{PAGE}" data-qid="{QUESTION.qid}" data-fid="{QUESTION.fid}">
        <div class="form-group {QUESTION.checkquestion_class} {CSS_PLAINTEXT}" id="qid_{QUESTION.qid}" data-type="{QUESTION.question_type}">
        <label <!-- BEGIN: display_left_label -->class="col-xs-24 col-sm-6 col-md-12 control-label"<!-- END: display_left_label -->>{QUESTION.title}<!-- BEGIN: required --><span class="text-danger"> (*)</span><!-- END: required --></label>
        <!-- BEGIN: placeholder --><p style="font-size: 11px;font-weight: normal;color: #999;">{QUESTION.placeholder}</p><!-- END: placeholder -->
        <div <!-- BEGIN: display_left_div -->class="col-xs-24 col-sm-18 col-md-12"<!-- END: display_left_div -->{QUESTION.show_container}>
            <input value="{CHECKQUESTION}" type="hidden" name="checkquestion[{QUESTION.qid}]" data-page="{PAGE}" data-qid="{QUESTION.qid}"/>
            <!-- BEGIN: textbox -->
            <input class="form-control"  data-page="{PAGE}" data-required="{QUESTION.required}" data-qid="{QUESTION.qid}" style="width:{QUESTION.questionlength}px" type="text" name="question[{QUESTION.qid}]" value="{QUESTION.value}" {QUESTION.readonly} />
            <!-- BEGIN: checkisexit -->
            <script type="text/javascript">
            
            	$('div[data-type="plaintext"]')
            $('input[name="question[{QUESTION.qid}]"]').change(function(){
                var tmp = $(this).val();
                $.post(nv_base_siteurl + '?' + nv_name_variable + '=' + nv_module_name + '&' + nv_fc_variable + '=viewform&ajax=1&quessid={QUESTION.qid}&formid={FORM.id}&text='+tmp, function(res) {
                    if (res != "OK") {
                        $('#checkisexit{QUESTION.qid}').html('');
                    } else {
                        $('#checkisexit{QUESTION.qid}').html('Dữ liệu này đã tồn tại.Vui lòng nhập thông tin khác');
                    }
                });
            });
            </script>
            <!-- END: checkisexit -->
            <!-- END: textbox -->

            <!-- BEGIN: date -->
            <div class="form-group">
                <div class="input-group">
                    <input data-page="{PAGE}" data-required="{QUESTION.required}" data-qid="{QUESTION.qid}"  class="form-control {QUESTION.datepicker}" style="width:{QUESTION.questionlength}px" value="{QUESTION.value}" type="text" id="question_{QUESTION.qid}" name="question[{QUESTION.qid}]" readonly="readonly" />
                    <span class="">
                        <button class="btn btn-default" type="button" onclick="$('#question_{QUESTION.qid}').datepicker('show');">
                            <em class="fa fa-calendar fa-fix">&nbsp;</em>
                        </button>
                    </span>
                </div>
            </div>
            <!-- END: date -->

            <!-- BEGIN: time -->
            <input type="time" data-page="{PAGE}" data-required="{QUESTION.required}" data-qid="{QUESTION.qid}"  class="form-control" style="width:{QUESTION.questionlength}px" id="question[{QUESTION.qid}]" name="question_{QUESTION.qid}" value="{QUESTION.value}">
            <!-- END: time -->

            <!-- BEGIN: textarea -->
            <textarea data-page="{PAGE}" data-required="{QUESTION.required}" data-qid="{QUESTION.qid}" name="question[{QUESTION.qid}]" style="width:100%" class="form-control" {QUESTION.readonly}>{QUESTION.value}</textarea>
            <!-- END: textarea -->

            <!-- BEGIN: editor -->
            {EDITOR}
            <!-- END: editor -->

            <!-- BEGIN: select -->
            <select data-page="{PAGE}" data-required="{QUESTION.required}" data-qid="{QUESTION.qid}" name="question[{QUESTION.qid}]" data-toggle="{QUESTION.qid}" class="m-bottom form-control" style="width:100%" {QUESTION.readonly}>
                <!-- BEGIN: loop -->
                <option value="{QUESTION_CHOICES.key}" {QUESTION_CHOICES.selected}>{QUESTION_CHOICES.value}</option>
                <!-- END: loop -->
            </select>
            <!-- BEGIN: choice_extend -->
            <blockquote class="form-inline toggle_{QUESTION.qid} {QUESTION_CHOICES.key}" {QUESTION_CHOICES.display}>
                <!-- BEGIN: loop -->
                <input type="text" class="form-control m-bottom" name="question_extend[{QUESTION.qid}][{FIELD_CHOICES_EXTEND.number}][{FIELD_CHOICES_EXTEND.key}]" value="{FIELD_CHOICES_EXTEND.value}" placeholder="{FIELD_CHOICES_EXTEND.text}" {FIELD_CHOICES_EXTEND.readonly} />
                <!-- END: loop -->
            </blockquote>
            <!-- END: choice_extend -->
            <!-- END: select -->

            <!-- BEGIN: radio -->
            <label for="lb_{QUESTION_CHOICES.id}" class="none_weight show">
                <input data-page="{PAGE}" data-required="{QUESTION.required}" data-qid="{QUESTION.qid}" type="radio" name="question[{QUESTION.qid}]" data-toggle="{QUESTION.qid}" value="{QUESTION_CHOICES.key}" data-id="lb_{QUESTION_CHOICES.id}" {QUESTION_CHOICES.checked} {QUESTION_CHOICES.readonly} />
                {QUESTION_CHOICES.value}
            </label>
            <!-- BEGIN: choice_extend -->
            <blockquote class="form-inline toggle_{QUESTION.qid} lb_{QUESTION_CHOICES.id}" {QUESTION_CHOICES.display}>
                <!-- BEGIN: loop -->
                <input type="text" class="form-control m-bottom" name="question_extend[{QUESTION.qid}][{QUESTION_CHOICES.number}][{FIELD_CHOICES_EXTEND.key}]" value="{FIELD_CHOICES_EXTEND.value}" placeholder="{FIELD_CHOICES_EXTEND.text}" {FIELD_CHOICES_EXTEND.readonly} />
                <!-- END: loop -->
            </blockquote>
            <!-- END: choice_extend -->
            <!-- END: radio -->

            <!-- BEGIN: checkbox -->
            <label for="lb_{QUESTION_CHOICES.id}" class="none_weight show"> <input data-page="{PAGE}" data-required="{QUESTION.required}" data-qid="{QUESTION.qid}"  type="checkbox" name="question[{QUESTION.qid}][]" value="{QUESTION_CHOICES.key}" id="lb_{QUESTION_CHOICES.id}" {QUESTION_CHOICES.checked} {QUESTION_CHOICES.readonly}> {QUESTION_CHOICES.value} </label>
            <!-- END: checkbox -->

            <!-- BEGIN: multiselect -->
            <select data-page="{PAGE}" data-required="{QUESTION.required}" data-qid="{QUESTION.qid}"  name="question[{QUESTION.qid}][]" multiple="multiple" class="form-control" {QUESTION.readonly} style="width:{QUESTION.questionlength}px">
                <!-- BEGIN: loop -->
                <option value="{QUESTION_CHOICES.key}" {QUESTION_CHOICES.selected}>{QUESTION_CHOICES.value}</option>
                <!-- END: loop -->
            </select>
            <!-- END: multiselect -->

            <!-- BEGIN: grid -->
            <table class="table">
                <tr>
                    <td>&nbsp;</td>
                    <!-- BEGIN: col -->
                    <th>{COL.value}</th>
                    <!-- END: col -->
                </tr>
                <!-- BEGIN: row -->
                <tr>
                    <th>{ROW.value}</th>
                    <!-- BEGIN: td -->
                    <td><input data-page="{PAGE}" data-required="{QUESTION.required}" data-qid="{QUESTION.qid}"  type="radio" name="question[{QUESTION.qid}]" value="{GRID.value}" {GRID.checked} /></td>
                    <!-- END: td -->
                </tr>
                <!-- END: row -->
            </table>
            <!-- END: grid -->

            <!-- BEGIN: table -->
            <table class="table table-striped table-bordered table-hover">
                <tr>
                    <td>&nbsp;</td>
                    <!-- BEGIN: col -->
                    <th>{COL.value}</th>
                    <!-- END: col -->
                </tr>
                <!-- BEGIN: row -->
                <tr>
                    <th>{ROW.value}</th>
                    <!-- BEGIN: td -->
                    <td><input type="text" data-page="{PAGE}" data-required="{QUESTION.required}" data-qid="{QUESTION.qid}"  class="form-control" name="question[{QUESTION.qid}][{NAME.col}][{NAME.row}]" value="{VALUE}" /></td>
                    <!-- END: td -->
                </tr>
                <!-- END: row -->
            </table>
            <!-- END: table -->

            <!-- BEGIN: file -->
            <div class="input-group">
                <input data-page="{PAGE}" data-required="{QUESTION.required}" data-qid="{QUESTION.qid}" type="text" class="form-control" name="question[{QUESTION.qid}]" id="photo_name_{QUESTION.qid}" value="{QUESTION.value}" style="width:{QUESTION.questionlength}px" readonly="readonly">
                <input type="hidden" value="0" name="new_file_{QUESTION.qid}"/>
                <span>
                    <button id="btn_browser_{QUESTION.qid}" class="btn btn-default" type="button" data-maxsize="{QUESTION.max_length}" data-maxsizemessage="{QUESTION.max_size_message}" data-allowext="{QUESTION.allowext}" data-forbidext="{QUESTION.forbidext}" data-wrongtype="{LANG.type_file_notallow}">
                        <em class="fa fa-folder-open-o fa-fix">&nbsp;</em> {LANG.file_selectfile}
                    </button>
                </span>
                <span id="uploading_{QUESTION.qid}" class="hidden">
                    <i class="fa fa-spin fa-spinner"></i>
                </span>
            </div>
            <em class="help-block"><strong>{LANG.field_upload_ext_note}:</strong> {QUESTION.file_type}</em>
            <!-- END: file -->

            <!-- BEGIN: scale -->
            <table class="table table-striped table-bordered table-hover">
                <tr>
                    <td>&nbsp;</td>
                    <!-- BEGIN: loop_i -->
                    <td class="text-center">{SCALE}</td>
                    <!-- END: loop_i -->
                    <td>&nbsp;</td>
                </tr>
                <tr>
                    <td>{SCALE_BEGIN_TITLE}</td>
                    <!-- BEGIN: loop_radio -->
                    <td class="text-center"><input type="radio" name="question[{QUESTION.qid}]" value="{SCALE}" {checked} /></td>
                    <!-- END: loop_radio -->
                    <td>{SCALE_END_TITLE}</td>
                </tr>
            </table>
            <!-- END: scale -->
            <span class="text-danger errmsg" id="checkisexit{QUESTION.qid}"></span>
        </div>
        </div>
    </div>
    <!-- END: loop -->
    </div>
</div>
<!-- END: main -->