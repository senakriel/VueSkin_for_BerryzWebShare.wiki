# 개요

이 문서는 [mAKEkr](https://github.com/mAKEkr)님의 [mAKEkr_Berryz](https://github.com/mAKEkr/mAKEkr_Berryz) 프로젝트의 [Berryz Webshare Skin Markup](https://github.com/mAKEkr/mAKEkr_Berryz/wiki/Berryz-Webshare-Skin-Markup)을 참조하여 필요한 기능들을 간략하게 정리한 페이지입니다.

더 상세한 사용법 등은 [해당 문서](https://github.com/mAKEkr/mAKEkr_Berryz/wiki/Berryz-Webshare-Skin-Markup)를 참조하시기 바랍니다.

<br></br><br></br>

# 파일 링크

스킨에 필요한 파일들을 사용하기 위한 링크 작성법입니다.

`.\Berryz WebShare\Responsive_Berryz_Skin` 디렉토리에 다음과 같은 파일이 존재하고
 
> css\style.css  
> index.html  
> setting.ini

`setting.ini`의 기본 설정이 다음과 같은 상황으로 간주한 설명입니다.
> skin=index.html  
> mimeType=text/html  
>  
> files+=css/style.css

만약 실제 디렉토리에 파일이 존재하더라도 `setting.ini`를 통해 설정해주시지 않으셨다면 링크가 제대로 걸리지 않습니다.

## SkinFile

`index.html`을 작성할 때 `.css` `.js` `.png` 등의 파일을 불러오기 위해서 `/$skin/style.css?action=SkinFile`와 같은 링크를 사용합니다.

<br></br><br></br>

# 조건문

Berryz Webshare Skin Markup에서는 조건문이 변수의 존재 여부를 확인합니다.  
일반적인 조건문과 달리 연산을 수행할 수 없습니다.

## \#if

변수의 존재여부를 확인합니다. ($files, $title, ...)

## \#else

if의 조건문이 맞지 않을 경우

## \#end

조건문이 끝났음을 알려줍니다. \#if문을 사용할 경우 \#end문 또한 포함되어야합니다.

## 예제
> \#if( $files )  
> &nbsp;&nbsp;&nbsp;*조건이 참인 경우($files 변수가 존재)*  
> \#else  
> &nbsp;&nbsp;&nbsp;*조건이 참이 아닌 경우(변수가 존재하지 않을 경우)*  
> \#end  

<br></br><br></br>

# 반복문(\#foreach)

foreach는 배열 안에 아이템의 갯수 만큼 반복 동작하는 명령어로, 자바스크립트의 for in 구문과 동일한 기능을 수행합니다.

## 예제
> \#foreach( $files )  
> &nbsp;&nbsp;&nbsp;*#files 변수에 들어갈 내용($name, $size, $date)*  
> \#end  

<br></br><br></br>

# 변수

변수는 php와 같이 $ 로 표시됩니다

## 크기 관련 변수

* $total_size - byte단위로 표시되며, 접근한 폴더가 위치한 디스크의 전체 크기를 표시합니다.
* $free_space - byte단위로 표시되며, 접근한 폴더가 위치한 디스크의 남은 크기를 표시합니다.

## 경로 관련 변수

* $address
* $upload_path

## 파일 목록 표시 관련 함수

* $files

* files안에 종속되는, foreach 반복문 안에서 사용되는 변수
> $link - a 태그에 사용할수있는 변수입니다. 주로 $name 과 같이 사용됩니다.  
> $name - 파일의 이름을 표시하는 변수입니다.  
> $size - 파일의 크기를 표시하는 변수입니다.  
> $date - 날짜의 이름을 표시하는 변수입니다.

## 출력 변수

* $current_login_id - 현재 로그인한 사용자의 아이디를 알려줍니다.

## 기타 논리 관련 변수

if에서 논리연산을 할 수 있는 변수입니다.

* $is_folder

## 기타 변수

* $version
* $revision
* $content
* $content_hide_back_button
* $show_files
* $title
* $display_upper
* $action_plugins
* $view_plugins