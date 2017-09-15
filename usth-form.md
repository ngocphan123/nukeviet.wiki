<?php

/**
 * @Project NUKEVIET 4.x
 * @Author VINADES.,JSC (contact@vinades.vn)
 * @Copyright (C) 2014 VINADES.,JSC. All rights reserved
 * @License GNU/GPL version 2 or any later version
 * @Createdate 24-06-2011 10:35
 */
if (! defined ( 'NV_IS_FILE_ADMIN' ))
	die ( 'Stop!!!' );

$id = $nv_Request->get_int ( 'id', 'get', 0 );

$answer_data = $db->query ( 'SELECT t1.*, t2.username, t2.last_name, t2.first_name FROM ' . NV_PREFIXLANG . '_' . $module_data . '_answer t1 LEFT JOIN ' . NV_USERS_GLOBALTABLE . ' t2 ON t1.who_answer = t2.userid WHERE t1.id = ' . $id )->fetch ();
if (empty ( $answer_data )) {
	nv_info_die ( $lang_global ['error_404_title'], $lang_global ['error_404_title'], $lang_global ['error_404_content'] );
}

$form_info = $db->query ( 'SELECT * FROM ' . NV_PREFIXLANG . '_' . $module_data . ' WHERE id=' . $answer_data ['fid'] )->fetch ();
$question_data = $db->query ( 'SELECT * FROM ' . NV_PREFIXLANG . '_' . $module_data . '_question
WHERE fid=' . $answer_data ['fid'] . ' AND status=1 ORDER BY weight ASC' )->fetchAll ();

$answer_data ['answer'] = unserialize ( $answer_data ['answer'] );

$xtpl = new XTemplate ( 'view_answer.tpl', NV_ROOTDIR . '/themes/' . $global_config ['module_theme'] . '/modules/' . $module_file );
$xtpl->assign ( 'LANG', $lang_module );
$xtpl->assign ( 'FORM_INFO', $form_info );
//$xtpl->assign ( 'FORM_DATA', nv_form_result ( $question_data, $answer_data ['answer'] ) );
$xtpl->assign ( 'COUNT', sprintf ( $lang_module ['report_count'], count ( $answer_data ) ) );
$question_info = $question_data;
$answer_info = $answer_data ['answer'];

$i = 1;
$page = 1;
$break = 0;
$datepicker = 0;
$plupload = 0;
$array_mime_type = array ();
$j=1;

global $error_array, $nv_Request;

foreach ( $question_info as $row ) {
	// Giá trị mặc định
	$row ['value'] = (isset ( $answer_info [$row ['qid']] ) and ! empty ( $answer_info [$row ['qid']] )) ? $answer_info [$row ['qid']] : $row ['default_value'];
	$row ['required'] = ($row ['required']) ? 'required' : '';
	$row ['user_editable'] = $row ['user_editable'] == - 1 ? $form_info ['user_editable'] : $row ['user_editable'];
	$row ['show_container'] = $row ['question_type'] == 'plaintext' ? ' style="display:none"' : '';
	if ($row ['question_type'] == 'plaintext' and strpos($row ['title'], 'table') > 0) {
		if($j <= 6) {
			$xtpl->assign ( 'CSS_PLAINTEXT', 'css-plaintext' );
			$row ['title'] = strip_tags ( $row ['title'] );
		}
		else {
			$xtpl->assign ( 'CSS_PLAINTEXT', 'center-plaintext' );
		}
		$j++;
	}
	else
		$xtpl->assign ( 'CSS_PLAINTEXT', 'css-control' );
	// Xử lý lại value tùy theo kiểu câu hỏi
	if (! empty ( $row ['value'] )) {
		if ($row ['question_type'] == 'file') {
			$file_prefix = md5 ( $global_config ['sitekey'] . $row ['fid'] . $row ['qid'] );
			$file_ext = nv_getextension ( $row ['value'] );
			$row ['value'] = substr ( $row ['value'], strlen ( 'form_' . $row ['fid'] . '/' ) );
			$row ['value'] = str_replace ( $file_prefix . '.' . $file_ext, $file_ext, $row ['value'] );
		}
	}

	$xtpl->assign ( 'QUESTION', $row );

	if ($row ['required']) {
		$xtpl->parse ( 'main.loop.required' );
	}

	if ($row ['break']) {
		$page ++;
		$break ++;
	}

	$xtpl->assign ( 'PAGE', $page );

	if ($row ['question_type'] == 'textbox' or $row ['question_type'] == 'number') {
		if ($answer_info and ! $row ['user_editable'] and isset ( $form_info ['filled'] )) {
			$row ['readonly'] = 'readonly="readonly"';
		}
		if ($row ['checkisexit']) {
			$xtpl->parse ( 'main.loop.textbox.checkisexit' );
		}
		$row ['value'] = empty ( $row ['value'] ) ? '' : $row ['value'];

		$xtpl->assign ( 'QUESTION', $row );
		$xtpl->parse ( 'main.loop.textbox' );
	} elseif ($row ['question_type'] == 'date') {
		$datepicker = 1;
		$row ['question_choices'] = unserialize ( $row ['question_choices'] );
		if ($row ['question_choices'] ['current_date'] == 1) {
			$row ['value'] = NV_CURRENTTIME;
		}
		$row ['value'] = (empty ( $row ['value'] )) ? '' : date ( 'd/m/Y', $row ['value'] );
		$row ['datepicker'] = ($answer_info and ! $row ['user_editable'] and isset ( $form_info ['filled'] )) ? '' : 'datepicker';
		$xtpl->assign ( 'QUESTION', $row );
		$xtpl->parse ( 'main.loop.date' );
	} elseif ($row ['question_type'] == 'time') {
		$row ['question_choices'] = unserialize ( $row ['question_choices'] );
		$row ['value'] = $row ['question_choices'] ['current_time'] ? NV_CURRENTTIME : $row ['value'];
		$row ['value'] = (empty ( $row ['value'] )) ? '' : date ( 'H:i', $row ['value'] );
		$xtpl->assign ( 'QUESTION', $row );
		$xtpl->parse ( 'main.loop.time' );
	} elseif ($row ['question_type'] == 'textarea') {
		if ($answer_info and ! $row ['user_editable'] and isset ( $form_info ['filled'] )) {
			$row ['readonly'] = 'readonly';
		}
		$row ['value'] = nv_htmlspecialchars ( nv_br2nl ( $row ['value'] ) );
		$xtpl->assign ( 'QUESTION', $row );
		$xtpl->parse ( 'main.loop.textarea' );
	} elseif ($row ['question_type'] == 'editor') {
		if (! defined ( 'NV_EDITOR_LOADED' )) {
			if (defined ( 'NV_EDITOR' )) {
				require_once NV_ROOTDIR . '/' . NV_EDITORSDIR . '/' . NV_EDITOR . '/nv.php';
			} elseif (! nv_function_exists ( 'nv_aleditor' ) and file_exists ( NV_ROOTDIR . '/' . NV_EDITORSDIR . '/ckeditor/ckeditor.js' )) {
				define ( 'NV_EDITOR', true );
				define ( 'NV_IS_CKEDITOR', true );
				$my_head .= '<script type="text/javascript" src="' . NV_BASE_SITEURL . NV_EDITORSDIR . '/ckeditor/ckeditor.js"></script>';
				function nv_aleditor($textareaname, $width = '100%', $height = '450px', $val = '', $customtoolbar = '') {
					global $module_data;

					$return = '<textarea style="width: ' . $width . '; height:' . $height . ';" id="' . $module_data . '_' . $textareaname . '" name="' . $textareaname . '">' . $val . '</textarea>';
					$return .= "<script type=\"text/javascript\">
					CKEDITOR.replace( '" . $module_data . "_" . $textareaname . "', {" . (! empty ( $customtoolbar ) ? 'toolbar : "' . $customtoolbar . '",' : '') . " width: '" . $width . "',height: '" . $height . "',});
					</script>";
					return $return;
				}
			}
			define ( 'NV_EDITOR_LOADED', true );
		}

		if (defined ( 'NV_EDITOR' ) and nv_function_exists ( 'nv_aleditor' )) {
			$row ['question_choices'] = unserialize ( $row ['question_choices'] );
			$row ['value'] = nv_htmlspecialchars ( nv_editor_br2nl ( $row ['value'] ) );

			$edits = nv_aleditor ( 'question[' . $row ['qid'] . ']', '100%', '350px', $row ['value'], ! $row ['question_choices'] ['editor_mode'] ? 'Basic' : '' );
			$xtpl->assign ( 'EDITOR', $edits );
			$xtpl->parse ( 'main.loop.editor' );
		} else {
			$row ['value'] = nv_htmlspecialchars ( nv_br2nl ( $row ['value'] ) );
			$row ['class'] = '';
			$xtpl->assign ( 'QUESTION', $row );
			$xtpl->parse ( 'main.loop.textarea' );
		}
	} elseif ($row ['question_type'] == 'select') {
		$row ['question_choices'] = unserialize ( $row ['question_choices'] );
		$row ['question_choices_extend'] = ! empty ( $row ['question_choices_extend'] ) ? unserialize ( $row ['question_choices_extend'] ) : array ();

		foreach ( $row ['question_choices'] as $key => $value ) {
			$xtpl->assign ( 'QUESTION_CHOICES', array (
					'key' => $key,
					'selected' => ($key == $row ['value']) ? ' selected="selected"' : '',
					'display' => ($key == $row ['value']) ? 'style="display: block"' : 'style="display: none"',
					"value" => $value
			) );
			$xtpl->parse ( 'main.loop.select.loop' );

			if (isset ( $row ['question_choices_extend'] [$key] )) {
				$number = 0;
				if ($answer_info and ! $row ['user_editable'] and isset ( $form_info ['filled'] )) {
					$readonly = 'readonly="readonly"';
				}
				foreach ( $row ['question_choices_extend'] [$key] as $key => $value ) {
					$xtpl->assign ( 'FIELD_CHOICES_EXTEND', array (
							"key" => $key,
							'value' => isset ( $answer_info_extend [$row ['qid']] [$number] [$key] ) ? $answer_info_extend [$row ['qid']] [$number] [$key] : '',
							'text' => $value,
							'number' => $number ++,
							'readonly' => $readonly
					) );
					$xtpl->parse ( 'main.loop.select.choice_extend.loop' );
				}
				$xtpl->parse ( 'main.loop.select.choice_extend' );
			}
		}

		if ($answer_info and ! $row ['user_editable'] and isset ( $form_info ['filled'] )) {
			$row ['readonly'] = 'readonly="readonly"';
		}
		$xtpl->assign ( 'QUESTION', $row );

		$xtpl->parse ( 'main.loop.select' );
	} elseif ($row ['question_type'] == 'radio') {
		$number = 0;
		$row ['question_choices'] = unserialize ( $row ['question_choices'] );
		$row ['question_choices_extend'] = ! empty ( $row ['question_choices_extend'] ) ? unserialize ( $row ['question_choices_extend'] ) : array ();

		foreach ( $row ['question_choices'] as $key => $value ) {
			$readonly = '';
			$row ['readonly'] = '';
			if ($answer_info and ! $row ['user_editable'] and isset ( $form_info ['filled'] )) {
				$row ['readonly'] = 'onclick="return false;"';
				$readonly = 'readonly="readonly"';
			}
			$xtpl->assign ( 'QUESTION_CHOICES', array (
					'id' => $row ['qid'] . '_' . $number ++,
					'key' => $key,
					'checked' => ($key == $row ['value']) ? ' checked="checked"' : '',
					'display' => ($key == $row ['value']) ? 'style="display: block"' : 'style="display: none"',
					'readonly' => $row ['readonly'],
					"value" => $value,
					'number' => $number
			) );

			if (isset ( $row ['question_choices_extend'] [$key] )) {
				foreach ( $row ['question_choices_extend'] [$key] as $key => $value ) {
					$xtpl->assign ( 'FIELD_CHOICES_EXTEND', array (
							"key" => $key,
							'value' => isset ( $answer_info_extend [$row ['qid']] [$number] [$key] ) ? $answer_info_extend [$row ['qid']] [$number] [$key] : '',
							'text' => $value,
							'readonly' => $readonly
					) );
					$xtpl->parse ( 'main.loop.radio.choice_extend.loop' );
				}

				$xtpl->parse ( 'main.loop.radio.choice_extend' );
			}

			$xtpl->parse ( 'main.loop.radio' );
		}
	} elseif ($row ['question_type'] == 'checkbox') {
		$row ['readonly'] = '';
		if ($answer_info and ! $row ['user_editable'] and isset ( $form_info ['filled'] )) {
			$row ['readonly'] = 'onclick="return false;"';
		}

		$number = 0;
		$row ['question_choices'] = unserialize ( $row ['question_choices'] );
		$row ['question_choices_extend'] = ! empty ( $row ['question_choices_extend'] ) ? unserialize ( $row ['question_choices_extend'] ) : array ();

		$valuecheckbox = (! empty ( $row ['value'] )) ? explode ( ',', $row ['value'] ) : array ();
		foreach ( $row ['question_choices'] as $key => $value ) {
			$xtpl->assign ( 'QUESTION_CHOICES', array (
					'id' => $row ['qid'] . '_' . $number ++,
					'key' => $key,
					'checked' => (in_array ( $key, $valuecheckbox )) ? ' checked="checked"' : '',
					'readonly' => $row ['readonly'],
					"value" => $value
			) );

			if (isset ( $row ['question_choices_extend'] [$key] )) {
				foreach ( $row ['question_choices_extend'] [$key] as $key => $value ) {
					$xtpl->assign ( 'FIELD_CHOICES_EXTEND', array (
							"key" => $key,
							'value' => isset ( $answer_info_extend [$row ['qid']] [$number] [$key] ) ? $answer_info_extend [$row ['qid']] [$number] [$key] : '',
							'text' => $value,
							'readonly' => ''
					) );
					$xtpl->parse ( 'main.loop.checkbox.choice_extend.loop' );
				}

				$xtpl->parse ( 'main.loop.checkbox.choice_extend' );
			}
			$xtpl->parse ( 'main.loop.checkbox' );
		}
	} elseif ($row ['question_type'] == 'multiselect') {
		$valueselect = (! empty ( $row ['value'] )) ? explode ( ',', $row ['value'] ) : array ();
		$row ['question_choices'] = unserialize ( $row ['question_choices'] );
		$row ['question_choices_extend'] = ! empty ( $row ['question_choices_extend'] ) ? unserialize ( $row ['question_choices_extend'] ) : array ();

		foreach ( $row ['question_choices'] as $key => $value ) {
			$xtpl->assign ( 'QUESTION_CHOICES', array (
					'key' => $key,
					'selected' => (in_array ( $key, $valueselect )) ? ' selected="selected"' : '',
					"value" => $value
			) );

			$xtpl->parse ( 'main.loop.multiselect.loop' );
			if (isset ( $row ['question_choices_extend'] [$key] )) {
				$number = 0;
				if ($answer_info and ! $row ['user_editable'] and isset ( $form_info ['filled'] )) {
					$readonly = 'readonly="readonly"';
				}
				foreach ( $row ['question_choices_extend'] [$key] as $key => $value ) {
					$xtpl->assign ( 'FIELD_CHOICES_EXTEND', array (
							"key" => $key,
							'value' => isset ( $answer_info_extend [$row ['qid']] [$number] [$key] ) ? $answer_info_extend [$row ['qid']] [$number] [$key] : '',
							'text' => $value,
							'number' => $number ++,
							'readonly' => $readonly
					) );
					$xtpl->parse ( 'main.loop.multiselect.choice_extend.loop' );
				}
				$xtpl->parse ( 'main.loop.multiselect.choice_extend' );
			}
		}
		if ($answer_info and ! $row ['user_editable'] and isset ( $form_info ['filled'] )) {
			$row ['readonly'] = 'readonly="readonly"';
		}

		$xtpl->assign ( 'QUESTION', $row );

		$xtpl->parse ( 'main.loop.multiselect' );
	} elseif ($row ['question_type'] == 'grid') {
		$question_choices = unserialize ( $row ['question_choices'] );

		// Loop collumn
		if (! empty ( $question_choices ['col'] )) {
			foreach ( $question_choices ['col'] as $choices ) {
				$xtpl->assign ( 'COL', array (
						'key' => $choices ['key'],
						'value' => $choices ['value']
				) );
				$xtpl->parse ( 'main.loop.grid.col' );
			}
		}

		// Loop row
		if (! empty ( $question_choices ['row'] )) {
			foreach ( $question_choices ['row'] as $choices ) {
				$xtpl->assign ( 'ROW', array (
						'key' => $choices ['key'],
						'value' => $choices ['value']
				) );

				if (! empty ( $question_choices ['col'] )) {
					foreach ( $question_choices ['col'] as $col ) {
						$value = $col ['key'] . '||' . $choices ['key'];
						$ck = $row ['value'] == $value ? 'checked' : '';
						$xtpl->assign ( 'GRID', array (
								'value' => $value,
								'checked' => $ck
						) );
						$xtpl->parse ( 'main.loop.grid.row.td' );
					}
				}

				$xtpl->parse ( 'main.loop.grid.row' );
			}
		}

		$xtpl->parse ( 'main.loop.grid' );
	} elseif ($row ['question_type'] == 'table') {
		$question_choices = unserialize ( $row ['question_choices'] );
		$row ['value'] = isset ( $answer_info [$row ['qid']] ) ? $answer_info [$row ['qid']] : '';

		// Loop collumn
		if (! empty ( $question_choices ['col'] )) {
			foreach ( $question_choices ['col'] as $choices ) {
				$xtpl->assign ( 'COL', array (
						'key' => $choices ['key'],
						'value' => $choices ['value']
				) );
				$xtpl->parse ( 'main.loop.table.col' );
			}
		}

		// Loop row
		if (! empty ( $question_choices ['row'] )) {
			foreach ( $question_choices ['row'] as $choices ) {
				$xtpl->assign ( 'ROW', array (
						'key' => $choices ['key'],
						'value' => $choices ['value']
				) );

				if (! empty ( $question_choices ['col'] )) {
					foreach ( $question_choices ['col'] as $col ) {
						$xtpl->assign ( 'NAME', array (
								'col' => $col ['key'],
								'row' => $choices ['key']
						) );
						$xtpl->assign ( 'VALUE', isset ( $row ['value'] [$col ['key']] [$choices ['key']] ) ? $row ['value'] [$col ['key']] [$choices ['key']] : '' );
						$xtpl->parse ( 'main.loop.table.row.td' );
					}
				}

				$xtpl->parse ( 'main.loop.table.row' );
			}
		}

		$xtpl->parse ( 'main.loop.table' );
	} elseif ($row ['question_type'] == 'file') {
		$row ['question_choices'] = unserialize ( $row ['question_choices'] );
		$row ['file_type'] = str_replace ( ',', ', ', $row ['question_choices'] ['type'] );
		$row ['max_size_message'] = sprintf ( $lang_module ['max_size_is'], nv_convertfromBytes ( $row ['max_length'] ) );
		$row ['allowext'] = $row ['forbidext'] = array ();
		if (empty ( $array_mime_type )) {
			$array_mime_type = nv_parse_ini_file ( NV_ROOTDIR . '/includes/ini/mime.ini', true );
		}
		$allowext = array_filter ( explode ( ',', $row ['question_choices'] ['type'] ) );
		$forbidext = array_filter ( explode ( ',', $row ['question_choices'] ['ext'] ) );
		foreach ( $allowext as $ext ) {
			if (isset ( $array_mime_type [$ext] )) {
				$row ['allowext'] = array_merge_recursive ( $row ['allowext'], array_keys ( $array_mime_type [$ext] ) );
			}
		}
		foreach ( $forbidext as $ext ) {
			$row ['forbidext'] [$ext] = $ext;
		}
		$row ['allowext'] = implode ( '|', array_unique ( $row ['allowext'] ) );
		$row ['forbidext'] = implode ( '|', array_unique ( $row ['forbidext'] ) );
		$xtpl->assign ( 'QUESTION', $row );
		$xtpl->parse ( 'main.loop.file' );

		$plupload = 1;
	} elseif ($row ['question_type'] == 'scale') {
		$row ['question_choices'] = unserialize ( $row ['question_choices'] );
		$scale_begin = $row ['question_choices'] ['begin'];
		$scale_end = $row ['question_choices'] ['end'];

		$xtpl->assign ( 'SCALE_BEGIN_TITLE', $scale_begin ['title'] );
		$xtpl->assign ( 'SCALE_END_TITLE', $scale_end ['title'] );

		for($i = $scale_begin ['value']; $i <= $scale_end ['value']; $i ++) {
			$xtpl->assign ( 'SCALE', $i );
			$xtpl->assign ( 'checked', ($row ['value'] == $i) ? 'checked="checked"' : '' );
			$xtpl->parse ( 'main.loop.scale.loop_i' );
			$xtpl->parse ( 'main.loop.scale.loop_radio' );
		}

		$xtpl->parse ( 'main.loop.scale' );
	}

	if (! empty ( $row ['placeholder'] )) {
		$xtpl->parse ( 'main.loop.placeholder' );
	}

	if ($row ['quesscol'] == '2') {
		$xtpl->parse ( 'main.loop.display_two_column' );
	} else {
		$xtpl->parse ( 'main.loop.display_one_column' );
	}

	if ($form_info ['question_display'] == 'question_display_left') {
		$xtpl->parse ( 'main.loop.display_left_label' );
		$xtpl->parse ( 'main.loop.display_left_div' );
	}

	if ($row ['break']) {
		$xtpl->parse ( 'main.loop.showidpage' );
	}

	$xtpl->parse ( 'main.loop' );
	$i ++;
}

if (isset ( $dis_title ) and $dis_title) {
	$xtpl->parse ( 'main.dis_title' );
}

if (isset ( $dis_description ) and $dis_description) {
	$xtpl->parse ( 'main.dis_description' );
}

if (isset ( $dis_description_html ) and $dis_description_html) {
	$xtpl->parse ( 'main.dis_description_html' );
}

if (isset ( $dis_form_info ) and $dis_form_info) {
	$xtpl->parse ( 'main.dis_form_info' );
}

if ($datepicker) {
	$xtpl->parse ( 'main.datepicker' );
}
if ($plupload) {
	$xtpl->parse ( 'main.plupload' );
}

if (empty ( $break )) {
	$xtpl->assign ( 'BREAK_PAGE', 'style="display: none;"' );
}

$xtpl->assign ( 'MAX_PAGE', $page );
$xtpl->assign ( 'CUR_PAGE', $nv_Request->get_int ( 'cur_page', 'post,get', 1 ) );

unset ( $answer_data, $question_data );
$page_title = sprintf ( $lang_module ['report_page_title'], $form_info ['title'] );

$xtpl->parse ( 'main' );
$contents = $xtpl->text ( 'main' );

include NV_ROOTDIR . '/includes/header.php';
echo nv_admin_theme ( $contents, false );
include NV_ROOTDIR . '/includes/footer.php';
