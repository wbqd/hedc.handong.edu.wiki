<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [개요](#%EA%B0%9C%EC%9A%94)
  - [About User Ban Module](#about-user-ban-module)
    - [User Ban 모듈의 사용자 차단 페이지](#user-ban-%EB%AA%A8%EB%93%88%EC%9D%98-%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%B0%A8%EB%8B%A8-%ED%8E%98%EC%9D%B4%EC%A7%80)
  - [서버 기본 정보](#%EC%84%9C%EB%B2%84-%EA%B8%B0%EB%B3%B8-%EC%A0%95%EB%B3%B4)
  - [서버 접속 방법](#%EC%84%9C%EB%B2%84-%EC%A0%91%EC%86%8D-%EB%B0%A9%EB%B2%95)
    - [FTP](#ftp)
    - [Sublime Text SFTP Plugin](#sublime-text-sftp-plugin)
    - [SSH](#ssh)
  - [서버 디렉토리 구조](#%EC%84%9C%EB%B2%84-%EB%94%94%EB%A0%89%ED%86%A0%EB%A6%AC-%EA%B5%AC%EC%A1%B0)
  - [HEDC 데이터베이스 접속 방법](#hedc-%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4-%EC%A0%91%EC%86%8D-%EB%B0%A9%EB%B2%95)
  - [데이터베이스 문서](#%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4-%EB%AC%B8%EC%84%9C)
- [User Ban Module](#user-ban-module)
  - [posting.php](#postingphp)
  - [user_ban.php](#user_banphp)
  - [templates/user_ban_body.tpl](#templatesuser_ban_bodytpl)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# 개요

이 문서는 HEDC 서버와 User Ban 모듈에 대한 개발자 문서입니다.

## About User Ban Module

User Ban 모듈은 다음과 같은 기능을 가집니다:

- 일주일에 두 번 이상 헬프데스크 서비스를 신청한 사용자가 그 주간에 더 이상 서비스를 신청하지 못하도록 차단.
- User Ban 목록에 관리자가 수동으로 추가한 사용자가 지정한 날짜까지 서비스를 신청하지 못하도록 차단.

### User Ban 모듈의 사용자 차단 페이지

https://hedc.handong.edu:40006/korean/user_ban.php
<div><img src="resources/AC0BDA8F-5058-4A78-A701-8BCF10462F1F.jpg"><br></div>
헬프데스크 신청 금지 페이지 사용 방법:

- 사용자의 ID를 왼쪽 하단 입력칸에 입력
- 'Ban Until' 하단 날짜 선택창에서 날짜를 선택
- 차단할 섹션을 선택
- 등록

## 서버 기본 정보

- 서버 사이드 언어: `PHP`
- CMS: `phpBB2`
  - `phpBB2`는 더 이상 유지보수되지 않고 있습니다. `phpBB2`에 대한 정보는 http://www.phpbb2refugees.com/ 을 참고하시기 바랍니다.
- 호스팅: [cafe24](http://hosting.cafe24.com/)
 - ID: `hedc`
 - PASSWD: `gksehd1457`
- 운영체제: `Linux`

## 서버 접속 방법

> 주의: 서버에 접속해 파일을 편집하거나 수정할 때는 모든 변경 사항이 웹사이트에 영향을 끼칠 수 있다는 점을 기억하시기 바랍니다.

### FTP
<div><img src="resources/D56E5632-0F66-46A1-BC59-689A3980D131.jpg"><br></div>
[파일질라](https://filezilla-project.org/) 등의 FTP 클라이언트 프로그램을 사용해서 접속

ID: `hedc`
PASSWD: `hedc1457`
URL: `hedc.handong.edu`
PORT: `21`

### Sublime Text SFTP Plugin

Sublime Text의 SFTP plugin을 사용해 서버에 접속할 수 있습니다. 다음 링크에 설치와 사용 방법이 소개되어 있습니다.

[Sublime Text SFTP](https://opentutorials.org/course/671/3794)

### SSH

터미널에 다음 명령어를 입력합니다.

`ssh hedc@hedc.handong.edu`

PASSWD: `hedc1457`

## 서버 디렉토리 구조

몇 가지 중요한 폴더와 파일에 대한 설명이 첨부된 디렉토리 구조도입니다.
```
hedc.handong.edu
└── korean
    ├── db -- [DB 핸들러]
    ├── includes -- [phpBB에서 사용하는 함수들의 모음]
    └── templates -- [웹 페이지 템플릿 파일]
    │   └── webmanager
    │       ├── CD05_05
    │       │   └── viewforum_body.tpl -- [User Ban 모듈로 연결되는 페이지]
    │       ├── sub_templates.cfg -- [템플릿 파일과 php 파일을 맵핑해주는 파일]
    │       └── user_ban_body.tpl -- [User Ban 모듈의 템플릿 파일]
    ├── posting.php -- [사용자가 한 주에 두 번 이상 헬프데스크 신청을 하지 못하게 막는 기능이 들어 있는 파일]
    └── user_ban.php -- [사용자 신청 금지 목록]
```
다른 디렉토리와 파일에 대한 설명은 [phpBB2 File Documentation](http://www.phpbbdoctor.com/doc_files.php)에 나와 있습니다.

> 하지만 HEDC 웹사이트는 [Ontoin](http://www.ontoin.com/)이라는 회사가 기존 phpBB2에서 수정을 한 버전을 사용하기 때문에 phpBB2가 가지는 고유한 파일 구조와는 다를 수 있습니다.

## HEDC 데이터베이스 접속 방법

현재로썬 CAFE24에서 제공하는 phpMyAdmin으로만 접속이 가능합니다. 다음 주소에서 접속이 가능합니다.

[wa64-074.cafe24.com/WebMysql](wa64-074.cafe24.com/WebMysql)

<div><img src="resources/98CD96DD-2FB7-4D19-A04F-60028BF0E83B.jpg"><br></div>
- ID: `hedc`
- PASSWD: `hedc1457`

## 데이터베이스 문서

[phpBB2 Database Documentation](http://www.phpbbdoctor.com/doc_tables.php)에 DB에 대한 설명이 되어 있습니다.

# User Ban Module

User ban 모듈은 주로 3가지 파일로 구성되어 있습니다.

## posting.php

이 파일은 phpBB2에서 글을 포스팅하는 기능을 제공합니다. 저는 이 파일을 사용자가 헬프데스크 페이지에서 일주일에 두 번 이상 신청하는 것을 방지하고, 차단 목록에 있는 사용자가 등록하는 것을 방지하게끔 수정했습니다.

구현은 다음과 같습니다. (line 1395 ~ 1596 in posting.php):
```php
//-- mod : custom user ban function --------------------------------------------------------------------------------
//-- author: 정인호
//-- date: 2014.3
//
// Prevent user to register more than two times in a week.
//

// 먼저 해당 유저의 포스트의 게시일을 받아온다
// $result가 끝날 때까지 루프를 돌리고
// 그리고 오늘 날짜에서 게시일을 빼서 7일 이내면 counter++
// counter가 2 이상이 되면 switch_not_approved_post 출력
//
// 주의: 중복 방지를 위해 모든 변수는 cf_ prefix 붙이기.
//
// -- 2014.04.14 수정 : 109번 포럼이 222번으로 변경.
// -- 2015.2.23 Add 231
// 로그인한 사용자가 222번 포럼에 쓴 모든 포스팅 시간을 쿼리한다. 단, 관리자 그룹은 제외.
if ( $forum_id == 222 ) {
	$cf_sql = 	"SELECT	p.post_time
				FROM	" . POSTS_TABLE . " p
				JOIN	" . USERS_TABLE . " u
				ON		u.user_id = p.poster_id
				WHERE	p.forum_id = 222
				AND		u.user_level = 0
				AND 	u.user_id = " . $userdata['user_id'];

	if (!($cf_result = $db->sql_query($cf_sql)))
	{
	        message_die (GENERAL_ERROR, 'Unable to retrieve post_time');
	}

	// 오늘 날짜에서 포스팅 날짜를 빼서 그 값이 7일보다 작으면 cf_counter를 ++한다.
	$cf_week_in_sec = 7 * 24 * 60 * 60;
	$cf_counter = 0;
	while ($cf_row = $db->sql_fetchrow($cf_result))
	{
		$cf_post_time = $cf_row['post_time'];
		if ((time() - $cf_post_time) < $cf_week_in_sec)
			$cf_counter++;
	}
	$db->sql_freeresult($cf_result);

	// 사용자 신청 금지 테이블에서 해당 유저가 있는지 쿼리한다. 이때 결과 정렬 순서는 ban_id의 역순이다. 역시 관리자 그룹은 제외.
	$cf_sql =	"SELECT		b.ban_until
				FROM		" . USER_BAN_TABLE . " b
				JOIN		" . USERS_TABLE . " u
				ON			u.user_id = b.user_id
				WHERE		u.user_id = " . $userdata['user_id'] . "
				AND			u.user_level = 0
				AND			b.ban_section = 'English HD'
				ORDER BY	b.ban_id DESC";

	if (!($cf_result = $db->sql_query($cf_sql)))
	{
	        message_die (GENERAL_ERROR, 'Unable to retrieve ban_until');
	}

	$cf_row = $db->sql_fetchrow($cf_result);

	$db->sql_freeresult($cf_result);

	$ban_flag = false;

	// 신청 금지 쿼리에서 결과가 있다면 해당일 까지 접근하지 못하게 막는다.
	if (!is_null($cf_row['ban_until']))
	{
		$ban_until = $cf_row['ban_until'];
		$cf_today = time();
		$timestamp = strtotime($ban_until);

		if (($timestamp - $cf_today) > 0)
			$ban_flag = true;
		else
			$ban_flag = false;
	}

	if ( $mode == 'newtopic' || ( $mode == 'editpost' && $post_data['first_post'] ) )
	{
		$template->assign_block_vars('switch_first_post', array());
	}

	// 만약 주 2회 이상 신청한 경우 알림 템플릿을 내보낸다.
	else if ($cf_counter > 1 && ( $mode != 'editpost' ) )
	{
		$template->assign_block_vars('switch_not_approved_post', array(
			'TIME' => time(),
			'CF_POST_TIME' => $cf_post_time,
			'CF_WEEK_IN_SEC' => $cf_week_in_sec,
			'CF_COUNTER' => $cf_counter,
			'CF_USER_NAME' => $userdata['username']
			)
		);
	}

	// 만약 신청 금지 리스트에 있는 경우 금지 템플릿을 내보낸다.
	else if ($ban_flag)
	{
		$template->assign_block_vars('switch_baned', array(
			'CF_USER_NAME' => $userdata['username'],
			'BAN_UNTIL' => $ban_until)
		);
	}
	else
	{
		$template->assign_block_vars('switch_not_first_post', array());
	}
}

// -- forum 231
if ( $forum_id == 231 ) {
	$cf_sql = 	"SELECT	p.post_time
				FROM	" . POSTS_TABLE . " p
				JOIN	" . USERS_TABLE . " u
				ON		u.user_id = p.poster_id
				WHERE	p.forum_id = 231
				AND		u.user_level = 0
				AND 	u.user_id = " . $userdata['user_id'];

	if (!($cf_result = $db->sql_query($cf_sql)))
	{
	        message_die (GENERAL_ERROR, 'Unable to retrieve post_time');
	}

	// 오늘 날짜에서 포스팅 날짜를 빼서 그 값이 7일보다 작으면 cf_counter를 ++한다.
	$cf_week_in_sec = 7 * 24 * 60 * 60;
	$cf_counter = 0;
	while ($cf_row = $db->sql_fetchrow($cf_result))
	{
		$cf_post_time = $cf_row['post_time'];
		if ((time() - $cf_post_time) < $cf_week_in_sec)
			$cf_counter++;
	}
	$db->sql_freeresult($cf_result);

	// 사용자 신청 금지 테이블에서 해당 유저가 있는지 쿼리한다. 이때 결과 정렬 순서는 ban_id의 역순이다. 역시 관리자 그룹은 제외.
	$cf_sql =	"SELECT		b.ban_until
				FROM		" . USER_BAN_TABLE . " b
				JOIN		" . USERS_TABLE . " u
				ON			u.user_id = b.user_id
				WHERE		u.user_id = " . $userdata['user_id'] . "
				AND			u.user_level = 0
				AND			b.ban_section = 'Korean HD'
				ORDER BY	b.ban_id DESC";

	if (!($cf_result = $db->sql_query($cf_sql)))
	{
	        message_die (GENERAL_ERROR, 'Unable to retrieve ban_until');
	}

	$cf_row = $db->sql_fetchrow($cf_result);

	$db->sql_freeresult($cf_result);

	$ban_flag = false;

	// 신청 금지 쿼리에서 결과가 있다면 해당일 까지 접근하지 못하게 막는다.
	if (!is_null($cf_row['ban_until']))
	{
		$ban_until = $cf_row['ban_until'];
		$cf_today = time();
		$timestamp = strtotime($ban_until);

		if (($timestamp - $cf_today) > 0)
			$ban_flag = true;
		else
			$ban_flag = false;
	}

	if ( $mode == 'newtopic' || ( $mode == 'editpost' && $post_data['first_post'] ) )
	{
		$template->assign_block_vars('switch_first_post', array());
	}

	// 만약 주 2회 이상 신청한 경우 알림 템플릿을 내보낸다.
	else if ($cf_counter > 1 && ( $mode != 'editpost' ) )
	{
		$template->assign_block_vars('switch_not_approved_post', array(
			'TIME' => time(),
			'CF_POST_TIME' => $cf_post_time,
			'CF_WEEK_IN_SEC' => $cf_week_in_sec,
			'CF_COUNTER' => $cf_counter,
			'CF_USER_NAME' => $userdata['username']
			)
		);
	}

	// 만약 신청 금지 리스트에 있는 경우 금지 템플릿을 내보낸다.
	else if ($ban_flag)
	{
		$template->assign_block_vars('switch_baned', array(
			'CF_USER_NAME' => $userdata['username'],
			'BAN_UNTIL' => $ban_until)
		);
	}
	else
	{
		$template->assign_block_vars('switch_not_first_post', array());
	}
}
// 실은 해당 페이지를 로드할 때 js로 경고창 띄우로 history.back()하게 만들어서 알림 템플릿과 신청 금지 템플릿은 보이지도 않지만, 혹시나 js 피해서 들어오는 사용자의 경우를 대비해서 php로도 대비 로직을 짜두었다. ;p

//-- fin mod : custom user ban function ----------------------------------------------------------------------------
```
## user_ban.php

이 파일은 관리자가 사용자를 차단 목록에 직접 추가할 수 있도록 하는 기능을 제공합니다.

구현은 다음과 같습니다.
```php
<?php


/*
 * 이 파일은 특정 유저를 특정 기간 동안 헬프데스크를 신청하지 못하게 막는 파일입니다.
 */
define('IN_PHPBB', true);
$phpbb_root_path = './';
include ($phpbb_root_path . 'extension.inc');
include ($phpbb_root_path . 'common.' . $phpEx);

//
// Start session management
//
$userdata = session_pagestart($user_ip, PAGE_INDEX);
init_userprefs($userdata);
//
// End session management
//

$page_title = 'User Ban';

include ($phpbb_root_path . 'includes/page_header.' . $phpEx);

$template->set_filenames(array (
	'body' => 'user_ban_body.tpl'
));

if (!empty ($_POST['ban_username']) && !empty ($_POST['ban_until']) && !empty ($_POST['ban_section'])) {
	$ban_username = $_POST['ban_username'];
	$ban_until = $_POST['ban_until'];
	$ban_section = $_POST['ban_section'];

	$sql = "SELECT	user_id
			FROM	" . USERS_TABLE . "
			WHERE	username = '$ban_username'";

	if (!($result = $db->sql_query($sql))) {
		message_die(GENERAL_ERROR, 'Unable to retrieve users');
	}

	$row = $db->sql_fetchrow($result);
	$db->sql_freeresult($result);

	if (!is_null($row['user_id'])) {
		$ban_user_id = $row['user_id'];
		$sql = "INSERT INTO " . USER_BAN_TABLE . "(user_id, ban_until, ban_section)
				VALUES ('$ban_user_id', '$ban_until', '$ban_section')";

		if (!($db->sql_query($sql))) {
			message_die(GENERAL_ERROR, 'Unable to retrieve users');
		}

		$sql = "SELECT	u.username
				,		u.user_realname
				,		b.ban_until
				,		b.ban_id
				,		b.ban_section
				FROM	" . USERS_TABLE . " u
				JOIN	" . USER_BAN_TABLE . " b
				ON		u.user_id = b.user_id
				ORDER BY b.ban_id";

		if (!($result = $db->sql_query($sql))) {
			message_die(GENERAL_ERROR, 'Unable to retrieve users');
		}
		$ban_index = 1;
		while ($row = $db->sql_fetchrow($result)) {
			$template->assign_block_vars('ban_list_row', array (
				'BAN_INDEX' => $ban_index,
				'BAN_ID' => $row['ban_id'],
				'USERNAME' => $row['username'],
				'USER_REALNAME' => $row['user_realname'],
				'BAN_UNTIL' => $row['ban_until'],
				'BAN_SECTION' => $row['ban_section']
			));
			$ban_index++;
		}
		$db->sql_freeresult($result);
	}
} else
	if (!empty ($_POST['ban_id'])) {
		$post_ban_id = $_POST['ban_id'];
		$sql = "DELETE FROM	" . USER_BAN_TABLE . "
				WHERE ban_id = " . $post_ban_id;

		if (!$db->sql_query($sql)) {
			message_die(GENERAL_ERROR, 'Unable to retrieve users');
		}

		$sql = "SELECT	u.username
				,		u.user_realname
				,		b.ban_until
				,		b.ban_id
				,		b.ban_section
				FROM	" . USERS_TABLE . " u
				JOIN	" . USER_BAN_TABLE . " b
				ON		u.user_id = b.user_id
				ORDER BY b.ban_id";

		if (!($result = $db->sql_query($sql))) {
			message_die(GENERAL_ERROR, 'Unable to retrieve users');
		}
		$ban_index = 1;
		while ($row = $db->sql_fetchrow($result)) {
			$template->assign_block_vars('ban_list_row', array (
				'BAN_INDEX' => $ban_index,
				'BAN_ID' => $row['ban_id'],
				'USERNAME' => $row['username'],
				'USER_REALNAME' => $row['user_realname'],
				'BAN_UNTIL' => $row['ban_until'],
				'BAN_SECTION' => $row['ban_section']
			));
			$ban_index++;
		}
		$db->sql_freeresult($result);
	} else {
		$sql = "SELECT	u.username
				,		u.user_realname
				,		b.ban_until
				,		b.ban_id
				,		b.ban_section
				FROM	" . USERS_TABLE . " u
				JOIN	" . USER_BAN_TABLE . " b
				ON		u.user_id = b.user_id
				ORDER BY b.ban_id";

		if (!($result = $db->sql_query($sql))) {
			message_die(GENERAL_ERROR, 'Unable to retrieve users');
		}
		$ban_index = 1;
		while ($row = $db->sql_fetchrow($result)) {
			$template->assign_block_vars('ban_list_row', array (
				'BAN_INDEX' => $ban_index,
				'BAN_ID' => $row['ban_id'],
				'USERNAME' => $row['username'],
				'USER_REALNAME' => $row['user_realname'],
				'BAN_UNTIL' => $row['ban_until'],
				'BAN_SECTION' => $row['ban_section']
			));
			$ban_index++;
		}
		$db->sql_freeresult($result);
	}

$template->pparse('body');

include ($phpbb_root_path . 'includes/page_tail.' . $phpEx);
?>
```
## templates/user_ban_body.tpl

이 파일은 user_ban.php에 대해 view 템플릿을 제공합니다.
```php
<span class="cattitle">헬프데스크 신청 금지 목록</span>
<table width="90%" cellpadding="2" cellspacing="1" border="0">
	<tr>
		<th>No.</th>
		<th>User ID</th>
		<th>User Name</th>
		<th>Ban Until</th>
		<th>Ban Section</th>
		<th>Delete</th>
	</tr>
	<!-- BEGIN ban_list_row -->
	<form name="delete_ban_form" action="user_ban.php" method="post" id="user_ban" onsubmit="return chkDeleteForm()">
		<tr>
			<td align="center">{ban_list_row.BAN_INDEX}</td>
			<td align="center">{ban_list_row.USERNAME}</td>
			<td align="center">{ban_list_row.USER_REALNAME}</td>
			<td align="center">{ban_list_row.BAN_UNTIL}</td>
			<td align="center">{ban_list_row.BAN_SECTION}</td>
			<td align="center"><input type="hidden" name="ban_id" value="{ban_list_row.BAN_ID}" /><input type="submit" value="Delete" class="mainoption" /></td>
		</tr>
	</form>
	<!-- END ban_list_row -->
	<tr bgcolor="#e5eecc">
		<td colspan="6" align="center"><strong>Add a new user</strong></td>
	</tr>
	<form name="add_ban_form" action="user_ban.php" method="post" id="user_ban" onsubmit="return chkAddForm()" >
		<tr bgcolor="#e5eecc">
			<td align="center"></td>
			<td align="center"><input type="text" name="ban_username" /></td>
			<td align="center"></td>
			<td align="center"><input type="date" name="ban_until" /></td>
			<td align="center">
				<input type="radio" name="ban_section" value="English HD">English HD
				<br>
				<input type="radio" name="ban_section" value="Korean HD">Korean HD
			</td>
			<td align="center"><input type="submit" value="등록" class="mainoption" /></td>
		</tr>
	</form>
</table>
<script>
function chkAddForm() {
	with (document.add_ban_form) {
		if (ban_username.value == "" ) { alert("금지할 ID를 입력하세요."); return false};
		if (ban_until.value == "" ) { alert("날짜를 입력하세요."); return false};
		if (ban_korean.value == "" ) { alert("금지할 헬프데스크 섹션을 선택하세요."); return false};
		if (confirm("사용자 '" + ban_username.value + "'(을)를 " + ban_until.value + "까지 " + ban_section.value + " 신청을 금지하도록 하시겠습니까?")) {
		    return true;
		} else {
		    return false;
		}
	}
}
function chkDeleteForm() {
	with (document.delete_ban_form) {
		if (confirm("삭제하시겠습니까?")) {
		    return true;
		} else {
		    return false;
		}
	}
}
</script>
```