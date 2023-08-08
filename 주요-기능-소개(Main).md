# 📌 Main
## ✔️ 메인 페이지
* 헤드 부분 좋아요 순으로 랭킹 나열
* 메인화면 들어오면 랜덤으로 게시글 리스트 나열, 카테고리 누르면 카테고리별 리스트 나열
* 리스트 페이징 처리 
* 카테고리별 리스트 페이징 처리
* 사이드바 페이지 이동 및 ajax를 이용한 회원 검색, 게시글 검색
## 💻 code
<details>
  <summary>PostMapper.xml</summary>
  <div markdown="">

````xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">

<mapper namespace="post">
<select id="postAll" resultType="PostVO" parameterType="map">
		select
		tp.post_number, tp.user_number, post_title, tu.user_nickname,
		 tp.post_date, tp.post_thumbnail
		from tbl_post tp
		left outer join tbl_user tu on tp.user_number = tu.user_number
		order
		by tp.post_date desc
		limit #{startRow}, #{rowCount}
	</select>

		<select id="getPostAll" resultType="PostVO" parameterType="map">
		select
		tp.post_number, tp.user_number, post_title, tu.user_nickname,
		 tp.post_date, tp.post_thumbnail
		from tbl_post tp
		left outer join tbl_user tu on tp.user_number = tu.user_number
		where tp.user_number = #{userNumber}
		order
		by tp.post_date desc
		limit #{startRow}, #{rowCount}
	</select>
	


	<select id="getTotal" resultType="_int">
		select count(post_number) 
		from tbl_post
		
	</select>
	
	
	<select id="getUserPost" parameterType="_int" resultType="_int">
		select count(post_number) 
		from tbl_post
		where user_number = #{userNumber}
		
	</select>

</mapper>
````
</div>
</details>

<details>
  <summary>MainFrontController.java</summary>
  <div markdown="">

````java
package com.cookpang.app.main;

import java.io.IOException;

import javax.servlet.ServletException;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

public class MainFrontController extends HttpServlet{
	
	@Override
	protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		
		doProcess(req, resp);
	}
	
	@Override
	protected void doPost(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		
		doProcess(req, resp);
	}
	protected void doProcess(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		String target = req.getRequestURI().substring(req.getContextPath().length());
		System.out.println(target);

		switch(target) {
		case "/mainOk.m" :
		new MainOkController().execute(req, resp);
		break;
		case "/mainAjaxOk.m" :
		new MainAjaxOkController().execute(req, resp);
		break;
		case "/mainSearch.m" :
		new MainSearchController().execute(req, resp);
		break;
		}
		
	}
	
	
	
}
````

</div>
</details>

<details>
  <summary>MainOkController.java</summary>
  <div markdown="">

````java
package com.cookpang.app.main;

import java.io.IOException;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

import javax.servlet.ServletException;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.cookpang.app.Execute;
import com.cookpang.app.main.dao.MainDAO;
import com.cookpang.app.post.vo.PostVO;
import com.cookpang.app.user.profileEdit.vo.ProfileEditVO;

public class MainOkController implements Execute {
	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		MainDAO mainDAO = new MainDAO();
		int total = 0;
		
		
		
		

		String temp = req.getParameter("page");

//		null인 경우는 게시판에 처음 이동하는 것이므로 1페이지를 띄워주면 된다.
		int page = temp == null ? 1 : Integer.valueOf(temp);

//		한 페이지에 몇 개의 게시물? 12개
		int rowCount = 12;
//		페이지 버튼 세트는? 5개씩
		int pageCount = 5;

		int startRow = (page - 1) * 12;

//		Math.ceil() 올림처리
		int endPage = (int) (Math.ceil(page / (double) pageCount) * pageCount);
//		endPage는 페이지 세트 당 마지막 번호를 의미한다.

		int startPage = endPage - (pageCount - 1);
//		staratPage는 페이지 세트 당 첫 번째 번호를 의미한다.

		List<PostVO> postList = null;

		Integer categoryNumber = null;
		try {
			categoryNumber = Integer.valueOf(req.getParameter("categoryNumber"));
		} catch (NumberFormatException e) {
			categoryNumber = 0;
		}
		
//		System.out.println(categoryNumber);
//		String postTitle;

		Map<String, Integer> pageMap = new HashMap<>();
		pageMap.put("startRow", startRow);
		pageMap.put("rowCount", rowCount);
		pageMap.put("categoryNumber", categoryNumber);
//		pageMap.put("postTitle", postTitle);

		if (categoryNumber == null || categoryNumber == 0) {
			postList = mainDAO.postAll(pageMap);
			total = mainDAO.getTotal();
		} else {
			postList = mainDAO.categoryList(pageMap);
			total = mainDAO.categoryTotal(categoryNumber);
		}
		System.out.println(postList);

		int realEndPage = (int) Math.ceil(total / (double) rowCount);

		endPage = endPage > realEndPage ? realEndPage : endPage;

		boolean prev = startPage > 1;
		boolean next = endPage != realEndPage;
		
//		rank
		List<PostVO> rankTotal = mainDAO.rankTotal();
//		System.out.println(rankTotal);
		System.out.println("ㅗㅜㅑ");
		System.out.println(rankTotal);
		req.setAttribute("rankTotal", rankTotal);
//		rank
		
		
		req.setAttribute("postList", postList);
		req.setAttribute("categoryNumber", categoryNumber);
		req.setAttribute("page", page);
		req.setAttribute("startPage", startPage);
		req.setAttribute("endPage", endPage);
		req.setAttribute("prev", prev);
		req.setAttribute("next", next);

		req.getRequestDispatcher("/app/main.jsp").forward(req, resp);

	}
}
````

</div>
</details>

<details>
  <summary>MainAjaxOkController.java</summary>
  <div markdown="">

````java
package com.cookpang.app.main;

import java.io.IOException;
import java.io.PrintWriter;
import java.util.List;

import javax.servlet.ServletException;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.cookpang.app.Execute;
import com.cookpang.app.main.dao.MainDAO;
import com.cookpang.app.user.profileEdit.vo.ProfileEditVO;
import com.cookpang.app.userList.vo.UserListVO;
import com.google.gson.Gson;
import com.google.gson.GsonBuilder;
import com.google.gson.JsonArray;
import com.google.gson.JsonParser;

public class MainAjaxOkController implements Execute {
	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		MainDAO mainDAO = new MainDAO();
		String findUser = req.getParameter("input");
		
		
		
		List<UserListVO> users = mainDAO.findUser(findUser);
		
		Gson gson = new GsonBuilder().serializeNulls().create();

		JsonArray userList = new JsonArray();
		
		System.out.println(users);
		
		for(UserListVO user : users) {
			String jsonString = gson.toJson(user);
			userList.add(JsonParser.parseString(jsonString));
		}
		
//		users.stream()
//	    .map(gson::toJson)
//	    .map(JsonParser::parseString)
//	    .forEach(userList::add);
		 
		System.out.println(userList.toString());
		
		resp.setContentType("application/json; charSet=utf-8");
		
		PrintWriter out = resp.getWriter();
	    out.print(userList.toString());
	    out.close();
	}
}

````
</div>
</details>

<details>
  <summary>MainSearchController.java</summary>
  <div markdown="">

````java
package com.cookpang.app.main;

import java.io.IOException;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

import javax.servlet.ServletException;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.cookpang.app.Execute;
import com.cookpang.app.main.dao.MainDAO;
import com.cookpang.app.post.vo.PostVO;

public class MainSearchController implements Execute {
	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		MainDAO mainDAO = new MainDAO();
		
		
		
		int total = 0;
		

		String temp = req.getParameter("page");

//		null인 경우는 게시판에 처음 이동하는 것이므로 1페이지를 띄워주면 된다.
		int page = temp == null ? 1 : Integer.valueOf(temp);

//		한 페이지에 몇 개의 게시물? 12개
		int rowCount = 12;
//		페이지 버튼 세트는? 5개씩
		int pageCount = 5;

		int startRow = (page - 1) * 12;

//		Math.ceil() 올림처리
		int endPage = (int) (Math.ceil(page / (double) pageCount) * pageCount);
//		endPage는 페이지 세트 당 마지막 번호를 의미한다.

		int startPage = endPage - (pageCount - 1);
//		staratPage는 페이지 세트 당 첫 번째 번호를 의미한다.
		

		String postTitle= req.getParameter("keyword");
		System.out.println(postTitle);
		total = mainDAO.searchTotal(postTitle);
		
		
		Map<String, Object> pageMap = new HashMap<>();
		pageMap.put("startRow", startRow);
		pageMap.put("rowCount", rowCount);
		pageMap.put("keyword", postTitle);
		System.out.println(pageMap);
		
		
		
		List<PostVO> postList = mainDAO.postSelect(pageMap);
		System.out.println(postList);
		
		if (postTitle == "keyword") {
			postList = mainDAO.postSelect(pageMap);
			total = mainDAO.searchTotal(postTitle);
		} 
		
		int realEndPage = (int) Math.ceil(total / (double) rowCount);

		endPage = endPage > realEndPage ? realEndPage : endPage;

		boolean prev = startPage > 1;
		boolean next = endPage != realEndPage;
		
//		rank
		List<PostVO> rankTotal = mainDAO.rankTotal();
//		System.out.println(rankTotal);
		
		req.setAttribute("rankTotal", rankTotal);
//		rank
//		System.out.println("page : "+page);
//		System.out.println("startPage : " + startPage);
//		System.out.println("endPage : " + endPage);
		
		
		req.setAttribute("pageMap", pageMap);
		req.setAttribute("postList", postList);
		req.setAttribute("page", page);
		req.setAttribute("startPage", startPage);
		req.setAttribute("endPage", endPage);
		req.setAttribute("prev", prev);
		req.setAttribute("next", next);
		req.setAttribute("keyword", postTitle);
		
		req.getRequestDispatcher("/app/main.jsp").forward(req, resp);
	}
}
````

</div>
</details>

<details>
  <summary>main.js</summary>
  <div markdown="">

````javaScript
// 여기서부터
// 검색창
let $search = $(".find2");
$search.click(() => {
	console.log("click");

	$(".sub-find").toggleClass("sub-find__close");
	$(".sub-find2").removeClass("sub-find2__close");
	// $(".sub-find").stop().animate({ left: "toggle" });
});

$(function() {
	$(".left_sub_menu").hide();
	$(".has_sub").click(function() {
		$(".left_sub_menu").fadeToggle(300);
	});
	// 왼쪽메뉴 드롭다운
	$(".sub_menu ul.small_menu").hide();
	$(".sub_menu ul.big_menu").click(function() {
		$("ul", this).slideToggle(300);
	});
	// 외부 클릭 시 좌측 사이드 메뉴 숨기기
	$(".overlay").on("click", function() {
		$(".left_sub_menu").fadeOut();
		$(".hide_sidemenu").fadeIn();
	});
});

// 알림창
let $search2 = $(".alarmm");
$search2.click(() => {
	console.log("click");

	$(".sub-find2").toggleClass("sub-find2__close");
	$(".sub-find").removeClass("sub-find__close");
	// $(".sub-find").stop().animate({ left: "toggle" });
});

$(function() {
	$(".left_sub_menu").hide();
	$(".has_sub").click(function() {
		$(".left_sub_menu").fadeToggle(300);
	});
	// 왼쪽메뉴 드롭다운
	$(".sub_menu ul.small_menu").hide();
	$(".sub_menu ul.big_menu").click(function() {
		$("ul", this).slideToggle(300);
	});
	// 외부 클릭 시 좌측 사이드 메뉴 숨기기
	$(".overlay").on("click", function() {
		$(".left_sub_menu").fadeOut();
		$(".hide_sidemenu").fadeIn();
	});
});

// 여기까지

// ================================================검색 Ajax==================================================== //

$('.search-btn').on('click', function() {
	let searchCate = $('.drop-down').val();

	if (searchCate == 'user') {
		$.ajax({
			url: '/mainAjaxOk.m',
			type: 'get',
			data: { input: $('.find-btn').val().trim() },
			dataType: 'json',
			success: function(result) {
				console.log(result);
				addUserInfo(result);
				//$('.find-btn').val('');
			},
			error: function(a, b, c) {
				console.log(c);
			}
		});
	} else {
		findPost($('.find-btn').val().trim());
	}
});

$('.find-btn').on('keyup', function(event) {
	let searchCate = $('.drop-down').val();

	if (event.which === 13) {
		if (searchCate == 'user') {
			$.ajax({
				url: '/mainAjaxOk.m',
				type: 'get',
				data: { input: $('.find-btn').val().trim() },
				dataType: 'json',
				success: function(result) {
					console.log(result);
					addUserInfo(result);
					//$('.find-btn').val('');
				},
				error: function(a, b, c) {
					console.log(c);
				}
			});
		} else {
			findPost($('.find-btn').val().trim());
		}
	}
});
// ================================================검색 Ajax==================================================== //

function findPost(keyword) {
	let form = document.createElement('form');
	form.setAttribute('charset', 'utf-8');
	form.setAttribute('method', 'get');
	form.setAttribute('action', '/mainSearch.m');

	var hiddenField = document.createElement("input");
	hiddenField.setAttribute("type", "hidden");
	hiddenField.setAttribute("name", "keyword");
	hiddenField.setAttribute("value", keyword);
	form.appendChild(hiddenField);

	document.body.appendChild(form);
	form.submit();
}





function addUserInfo(result) {


	let text = '';
	console.log(result);
	result.forEach(info => {

		if (info.userProfileImageSystemName == null) {
			text += `
			<div class="search-man">
				<div class="man-left">
					<a href="#"> <img
						src="https://www.thechooeok.com/common/img/default_profile.png" alt="${info.userProfileImageSystemName}"
						class="man-img" />
					</a>
				</div>`

		} else {
			text += `
			<div class="search-man">
				<div class="man-left">
					<a href="#"> <img
						src="/upload/${info.userProfileImageSystemName}" alt="${info.userProfileImageSystemName}"
						class="man-img" />
					</a>
				</div>`
		}

		if (info.userNumber == userNumber) {
			text += `<div class="man-right">
					<div class="man-id">
						<a href="/mypage/mypageOk.my?userNumber=${info.userNumber}"> ${info.userNickName} </a>
						
					</div>
					<div class="man-name">
						${info.userName}
					</div>
				</div>
				
				</div>`

		} else {
			text += `	<div class="man-right">
					<div class="man-id">
						<a href="/user/youPage.us?userNumber=${info.userNumber}"> ${info.userNickName} </a>
						
					</div>
					<div class="man-name">
						${info.userName}
					</div>
				</div>
				
				</div>`
		}

	});

	$('.recent-searches-box').html(text);
}



//==========================================클릭 이벤트 할꺼임 건들지 마삼 카테고리꺼임==================================




// 새로고침 때문에 click이벤트를 줘도 console.log를 해도 콘솔에 값이 안나온다.
// 그렇기 때문에 click이벤트를 주는것이 아니라 로드가 된 다음을 생각하자
// 역시 ajax 공부를 하는게 짱이다
$(document).ready(function() {
	const urlSearch = new URLSearchParams(location.search);
	const categoryNumber = urlSearch.get('categoryNumber');

	let $cateBox = $(".category-box");

	for (let i = 0; i < $cateBox.length; i++) {
		if ($cateBox.eq(i).data("id") == categoryNumber) {
			$cateBox.eq(i).addClass('selected');
		}
	}

});
````

</div>
</details>

<details>
  <summary>main.jsp</summary>
  <div markdown="">

````jsp
<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c"%>
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta http-equiv="X-UA-Compatible" content="IE=edge" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>cookpang</title>
<link rel="stylesheet"
	href="${pageContext.request.contextPath}/assets/css/main.css" />
<link rel="icon"
	href="${pageContext.request.contextPath}/assets/img/main/cookpang.png"
	type="image/x-icon" />
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link
	href="https://fonts.googleapis.com/css2?family=Josefin+Slab:ital@1&display=swap"
	rel="stylesheet" />
<link rel="stylesheet"
	href="https://cdn.jsdelivr.net/gh/projectnoonnu/noonfonts_2001@1.1/GmarketSansMedium.woff" />
<link
	href="https://fonts.googleapis.com/css2?family=Nanum+Gothic+Coding:wght@400;700&family=Noto+Sans+KR:wght@100;300;400;500;700;900&display=swap"
	rel="stylesheet" />
	
	<link rel="stylesheet" href="//cdn.jsdelivr.net/npm/font-applesdgothicneo@1.0/all.min.css">
<script src="https://kit.fontawesome.com/9416f63361.js"
	crossorigin="anonymous"></script>

</head>
<body>
	<div id="body-main">
		<div id="main-header"></div>
		<div id="main-body">
			<div class="body-main-page">
				<div class="main-body-header">

					<div class="main-header-rank">
						<div class="tropy-img">
							<img
								src="${pageContext.request.contextPath}/assets/img/main/icons.gif"
								alt="" style="margin-top: 7px; width:50px ;height:41px;">
						</div>
						<c:forEach var="rank" begin="0" end="8" step="1" items="${rankTotal}" varStatus="status">
							<c:choose>
								<c:when test="${not empty rankTotal}">
									<div class="rank-round">
										<a href="${pageContext.request.contextPath}/post/postReadOk.po?postNumber=${rank.getPostNumber()}" class="rank-a">
											<div class="rank-img">
												<%-- https://cdn-bastani.stunning.kr/prod/users/3dbbdc56-858d-4d0e-b467-1463957476e3/avatar/ZQdoCULUEydS7bnM.image.jpg.small?q=60&t=crop&s=300x300 이미지에 넣는거--%>
												<img src="/upload/${rank.getPostThumbnail()}"
													alt="">

											</div>
										</a> 
										<span class="number">
										<c:out value = "${status.count}"/>
										</span>
									</div>

								</c:when>
							</c:choose>
						</c:forEach>
						<!-- <div class="rank-round">
							<div class="rank-img">
								<img
									src="https://2bob.co.kr/data/recipe/20210304174955-ZE7O3.jpg"
									alt="">
							</div>
							<span class="number">2</span>
						</div>

						<div class="rank-round">
							<div class="rank-img">
								<img
									src="https://2bob.co.kr/data/recipe/20210304154326-2QD8M.jpg"
									alt="">
							</div>
							<span class="number">3</span>
						</div>

						<div class="rank-round">
							<div class="rank-img">
								<img
									src="https://2bob.co.kr/data/recipe/20210218140828-NDJUY.jpg"
									alt="">
							</div>
							<span class="number">4</span>
						</div>

						<div class="rank-round">
							<div class="rank-img">
								<img
									src="https://2bob.co.kr/data/recipe/20210923170425-BIXZO.jpg"
									alt="">
							</div>
							<span class="number">5</span>
						</div>

						<div class="rank-round">
							<div class="rank-img">
								<img
									src="
                    https://2bob.co.kr/data/recipe/20210826165658-WNVO3.jpg"
									alt="">
							</div>
							<span class="number">6</span>
						</div>

						<div class="rank-round">
							<div class="rank-img">
								<img
									src="https://2bob.co.kr/data/recipe/20210923153812-924SC.jpg"
									alt="">
							</div>
							<span class="number">7</span>
						</div>

						<div class="rank-round">
							<div class="rank-img">
								<img
									src="https://2bob.co.kr/data/recipe/20210826151005-V9DSL.jpg"
									alt="">
							</div>
							<span class="number">8</span>
						</div> -->


					</div>

				</div>

				<!-- 카테고리 -->
				<%-- <c:forEach var="category" items="${categories}">
					<li><a href="category.jsp?id=${category.id}">${category.name}</a></li>
				</c:forEach> --%>

				<div class="main-body-bottom">
					<ul class="category-menu">
						<li class="category-box" data-id="1">
						<a class="recipe-category"
							href="${pageContext.request.contextPath}/mainOk.m?categoryNumber=1">
								<img
								src="${pageContext.request.contextPath}/assets/img/main/rice.png"
								alt="rice">
								<p class="category-name">밥요리</p>
						</a></li>
						<li class="category-box" data-id="2"><a class="recipe-category"
							href="${pageContext.request.contextPath}/mainOk.m?categoryNumber=2">
								<img
								src="${pageContext.request.contextPath}/assets/img/main/cooking.png"
								alt="cooking">
								<p class="category-name">국&탕</p>

						</a></li>
						<li class="category-box" data-id="3"><a class="recipe-category"
							href="${pageContext.request.contextPath}/mainOk.m?categoryNumber=3">
								<img
								src="${pageContext.request.contextPath}/assets/img/main/soup.png"
								alt="soup" style="margin-left: 13px;">
								<p class="category-name">찌개&전골</p>


						</a></li>
						<li class="category-box" data-id="5"><a class="recipe-category"
							href="${pageContext.request.contextPath}/mainOk.m?categoryNumber=5">
								<img
								src="${pageContext.request.contextPath}/assets/img/main/kimchi.png"
								alt="kimchi">
								<p class="category-name">밑반찬</p>

						</a></li>
						<li class="category-box" data-id="4"><a class="recipe-category"
							href="${pageContext.request.contextPath}/mainOk.m?categoryNumber=4">
								<img
								src="${pageContext.request.contextPath}/assets/img/main/stir.png"
								alt="stir">
								<p class="category-name">볶음요리</p>

						</a></li>
						<li class="category-box" data-id="15"><a class="recipe-category"
							href="${pageContext.request.contextPath}/mainOk.m?categoryNumber=15">
								<img
								src="${pageContext.request.contextPath}/assets/img/main/beefsteak.png"
								alt="beefsteak" style="margin-left: 22px;">
								<p class="category-name">구이(고기/생선)</p>

						</a></li>
						<li class="category-box" data-id="6"><a class="recipe-category"
							href="${pageContext.request.contextPath}/mainOk.m?categoryNumber=6">
								<img
								src="${pageContext.request.contextPath}/assets/img/main/dumplings.png"
								alt="dumplings" style="margin-left: 5px;">
								<p class="category-name">찜&조림</p>

						</a></li>
						<li class="category-box" data-id="11"><a class="recipe-category"
							href="${pageContext.request.contextPath}/mainOk.m?categoryNumber=11">
								<img
								src="${pageContext.request.contextPath}/assets/img/main/fried.png"
								alt="fried">
								<p class="category-name">튀김</p>

						</a></li>
						<br>
						<li class="category-box" data-id="8"><a class="recipe-category"
							href="${pageContext.request.contextPath}/mainOk.m?categoryNumber=8">
								<img alt="noodle" src="${pageContext.request.contextPath}/assets/img/main/noodles.png">
								<p class="category-name">국수</p>

						</a></li>
						<li class="category-box" data-id="10"><a class="recipe-category"
							href="${pageContext.request.contextPath}/mainOk.m?categoryNumber=10">	
								<img
								src="${pageContext.request.contextPath}/assets/img/main/sushi.png"
								alt="sushi" style="margin-left: 17px;">
								<p class="category-name">김밥&초밥</p>

						</a></li>
						<li class="category-box" data-id="7"><a class="recipe-category"
							href="${pageContext.request.contextPath}/mainOk.m?categoryNumber=7">
								<img
								src="${pageContext.request.contextPath}/assets/img/main/chicken.png"
								alt="chicken" style="margin-left: 17px;">
								<p class="category-name">야식&술안주</p>

						</a></li>
						<li class="category-box" data-id="12"><a class="recipe-category"
							href="${pageContext.request.contextPath}/mainOk.m?categoryNumber=12">
								<img alt="spaghetti" src="${pageContext.request.contextPath}/assets/img/main/spaghetti.png"
								style="margin-left: 8px;">
								<p class="category-name">스파게티</p>

						</a></li>
						<li class="category-box" data-id="13"><a class="recipe-category"
							href="${pageContext.request.contextPath}/mainOk.m?categoryNumber=13">
								<img alt="korean" src="${pageContext.request.contextPath}/assets/img/main/korean.png" style="margin-left: 13px;">
								<p class="category-name">간식&분식</p>

						</a></li>
						<li class="category-box" data-id="14"><a class="recipe-category"
							href="${pageContext.request.contextPath}/mainOk.m?categoryNumber=14">
								<img alt="coffee" src="${pageContext.request.contextPath}/assets/img/main/coffee-mug.png">
								<p class="category-name">디저트</p>

						</a></li>
						<li class="category-box" data-id="9"><a class="recipe-category"
							href="${pageContext.request.contextPath}/mainOk.m?categoryNumber=9">
								<img alt="salad" src="${pageContext.request.contextPath}/assets/img/main/salad.png">
								<p class="category-name">샐러드</p>

						</a></li>
						<li class="category-box" data-id="16"><a class="recipe-category"
							href="${pageContext.request.contextPath}/mainOk.m?categoryNumber=16">
								<img
								src="${pageContext.request.contextPath}/assets/img/main/sandwich.png"
								alt="sandwich" style="margin-left: 29px;">
								<p class="category-name">토스트&샌드위치</p>

						</a></li>

					</ul>
				</div>
				<!-- 카테고리 -->


				<c:choose>
					<c:when test="${not empty postList}">
						<!-- 빠른 for문 -->
						<!-- 아래 친구들을 div로 감싸고 복사해서 ajax로 사용 -->
						<div class="aaa">
							<c:forEach var="post" items="${postList}">


								<div class="bbb">

																								
								<%-- ${post.getFiles()} 이미지코드에 넣기--%>
<!-- 									<a href="#"> <img src="https://img.insight.co.kr/static/2023/02/24/700/img_20230224130814_f2w78110.webp" class="main-img" /> -->
									<a href="${pageContext.request.contextPath}/post/postReadOk.po?postNumber=${post.getPostNumber()}"> <img src="/upload/${post.getPostThumbnail()}" alt="${post.getPostThumbnail()}" class="main-img" />

									</a>
									<div class="text-box">
										<a href="${pageContext.request.contextPath}/user/youPage.us?userNumber=${post.getUserNumber()}" class="text-nick">${post.getUserNickName()}</a><br>
										<a href="${pageContext.request.contextPath}/post/postReadOk.po?postNumber=${post.getPostNumber()}" class="text-title">${post.getPostTitle()}</a>
									</div>
								</div>


							</c:forEach>
						</div>
					</c:when>
					<c:otherwise>
						<tr>
							<!-- 테이블에서 여러 칼럼을 합칠때 쓰는거 colspan -->
							<td colspan="3" align="center">.</td>
						</tr>
					</c:otherwise>
				</c:choose>




				<div class="paging">
					<p class="paging-btn">
						<c:if test="${prev}">
							<a
								href="${pageContext.request.contextPath}/mainOk.m?page=${startPage - 1}&categoryNumber=${categoryNumber}"
								class="paging-button">
								<img
								src="https://2bob.co.kr/skin/nodskin_argio/images/paging_prev.jpg"
								alt="" class="direction">
							</a>
						</c:if>
					</p>
					<p class="paging-num">
						
						<c:if test="${empty keyword}">
							<c:forEach var="q" begin="${startPage}" end="${endPage}">
							<c:choose>
								<c:when test="${!(q == page)}">
									<a
										href="${pageContext.request.contextPath}/mainOk.m?page=${q}&categoryNumber=${categoryNumber}">
										<c:out value="${q}" />
									</a>
								</c:when>
								<c:otherwise>
									<a href="#" class="btnColor"> <c:out value="${q}" />
									</a>
								</c:otherwise>
							</c:choose>
						</c:forEach>
						</c:if>
						
						<c:if test="${not empty keyword}">
							<c:forEach var="q" begin="${startPage}" end="${endPage}">
							<c:choose>
								<c:when test="${!(q == page)}">
									<a
										href="${pageContext.request.contextPath}/mainSearch.m?page=${q}&keyword=${keyword}">
										<c:out value="${q}" />
									</a>
								</c:when>
								<c:otherwise>
									<a href="#" class="btnColor"> <c:out value="${q}" />
									</a>
								</c:otherwise>
							</c:choose>
						</c:forEach>
						</c:if>

					</p>
					<p class="paging-btn">
						<c:if test="${next}">
							<a
								href="${pageContext.request.contextPath}/mainOk.m?page=${endPage + 1}&categoryNumber=${categoryNumber}">
								<img
								src="https://2bob.co.kr/skin/nodskin_argio/images/paging_next.jpg"
								alt="다음으로">
							</a>
						</c:if>
					</p>
					<!-- <p class="paging-btn" id="paging-last">
						<a href="#"> <img
							src="https://2bob.co.kr/skin/nodskin_argio/images/paging_d_next.jpg"
							alt="마지막으로">
						</a>
					</p> -->
				</div>



			</div>
			<!-- 여기서부터 -->
			<!-- 사이드 바 -->
			<div class="body-side-bar">
				<div class="sidebar-menu">
					<li class="sidebar-name"><a href="${pageContext.request.contextPath}/mainOk.m">
						<img alt="!" src="${pageContext.request.contextPath}/assets/img/main/logo3.png" class="logo-img">
					</a></li>

					<ul class="sidebar-ul">
						<li class="sidebar-li">
							<div class="li-box">
								<i class="fa-solid fa-house"></i> <a
									href="${pageContext.request.contextPath}/mainOk.m">홈</a>
							</div>
						</li>
						<li class="sidebar-li">
							<div class="li-box">
								<i class="fa-solid fa-magnifying-glass"></i> <a href="#"
									class="find2">검색</a>
								<!-- 검색 -->
							</div>
						</li>
						<li class="sidebar-li">
							<div class="li-box">
								<i class="fa-regular fa-heart"></i> <a href="#" class="alarmm">알림</a>
							</div>
						</li>
						<li class="sidebar-li">
							<div class="li-box">
								<i class="fa-regular fa-square-plus"></i> <a href="${pageContext.request.contextPath}/post/postWrite.po">만들기</a>
							</div>
						</li>
						<li class="sidebar-li">
							<div class="li-box">
								<i class="fa-regular fa-bookmark"></i> <a href="  ${pageContext.request.contextPath}/mypage/mypageOk.my ">찜한 레시피</a>
							</div>
						</li>
				<li class="sidebar-li">
							<div class="li-box">

								<i class="fa-regular fa-user"></i> 
						<c:choose>
							 	<c:when test="${empty sessionScope.userNumber}">
							 	<a href="${pageContext.request.contextPath}/user/login.us">프로필</a>
							</c:when> 
								<c:otherwise>
								<a href="${pageContext.request.contextPath}/mypage/mypageOk.my">프로필</a>
								</c:otherwise>
					</c:choose>

							</div>
						</li>
					</ul>


					<div class="btn-group">
						<li class="sidebar-login">
						<c:choose>
								<c:when test="${empty sessionScope.userNumber}">
									<a href="${pageContext.request.contextPath}/user/login.us">로그인</a>
						</c:when>
						<c:otherwise>
							<a href="${pageContext.request.contextPath}/user/logoutOk.us">로그아웃</a>
						</c:otherwise>
						</c:choose>
						</li>
					</div>

				</div>


				<%-- <c:choose>
						<c:when test="${not empty findUser}">
							<div class="recent-searches-box">
								<c:forEach var="user" items="${findUser}">
									<div class="search-man">
										<!-- 검색 결과를 출력하는 부분 -->
									</div>
								</c:forEach>
							</div>
						</c:when>
						<c:otherwise>
							<div class="recent-searches-box">
								<!-- 최근 검색 항목을 출력하는 부분 -->
							</div>
						</c:otherwise>
					</c:choose> --%>

				<!-- 검색 창 -->
				<div class="userList">
					<article class="sub-find">

						<div class="search-box">
							<div class="search-box2">
								<h1 class="qqq">검색</h1>
							</div>
							<div class="search-box3">
								<!-- 사이드바 드롭다운 추가 -->
								<select class="drop-down" id="drop-down" name="fruits">
									<option value="user" class="drop-down-option">회원</option>
									<option value="post" class="drop-down-option">게시물</option>
								</select> <input type="text" class="find-btn" id="find-btn" name="searchInput" placeholder="검색" />
								<button type="button" class="search-btn">검색</button>
								<!-- 사이드바 드롭다운 추가 -->
							</div>
						</div>
						<div class="recent-searches">
							<h3 class="recent-searches2">검색 항목</h3>
						</div>



						<div class="recent-searches-box">
<!-- ======================================== -->
							<%-- <div class="search-man">
								<div class="man-left">
									<!-- <a href="#"> -->
									<a href="#"> <img
										src="${user.getUserProfileImageSystemName }" alt="#"
										class="man-img" /> <!-- </a> -->
									</a>
								</div>
								<div class="man-right">
									<div class="man-id">
										<a href="#"> ${user.getUserNicname} </a>
										<!-- <a href="#" class="man-id2">hot_boy</a> -->
									</div>
									<div class="man-name">
										${user.getUserName}
										<!-- <a href="#" class="man-name2">이동재</a> -->
									</div>
								</div>
								<div class="delete-btn">
									<div class="delete-btn2">
										<!-- <button class="alarm-btn">삭제</button> -->
									</div>
								</div>
							</div> --%>
<!-- ======================================== -->

						</div>



					</article>
				</div>
				<!-- 검색 창 -->



				<!-- 알림 창 -->
				<article class="sub-find2">
					<div class="search-box2">
						<div class="alarm">
							<h1 class="qqq">알림</h1>
						</div>
					</div>
					<div class="alarm-box">
						<div class="new-alarm">
						준비중인 서비스 입니다.
							<!-- <div>
								<h4 class="alarm-date">이번주</h4>
							</div>
							<div class="boxboxbox">
								<div class="search-man">
									<div class="man-left2">
										<a href="#">
										<a href="#"> <img
											src="https://cdn.eyesmag.com/content/uploads/posts/2023/02/01/main-78a4be17-7f32-4801-b67a-90db5b811916.jpg"
											alt="#" class="man-img" />
										</a>
										</a>
									</div>
									<div class="alarm-right">
										<div class="alarm-id">
											<a href="#" class="alarm-font">hot_boy</a> 님이 회원님을 팔로우하기
											시작했습니다.
										</div>
									</div>
									<div class="delete-btn3">
										<div class="delete-btn2">
											<button class="alarm-btn">삭제</button>
										</div>
									</div>
								</div>

								<div class="search-man">
									<div class="man-left2">
										<a href="#">
										<a href="#"> <img
											src="https://cdn.eyesmag.com/content/uploads/posts/2023/02/01/main-78a4be17-7f32-4801-b67a-90db5b811916.jpg"
											alt="#" class="man-img" />
										</a>
										</a>
									</div>
									<div class="alarm-right">
										<div class="alarm-id">
											<a href="#" class="alarm-font">hot_boy</a> 님이 회원님을 팔로우하기
											시작했습니다.
										</div>
									</div>
									<div class="delete-btn3">
										<div class="delete-btn2">
											<button class="alarm-btn">삭제</button>
										</div>
									</div>
								</div>

								<div class="search-man">
									<div class="man-left2">
										<a href="#">
										<a href="#"> <img
											src="https://cdn.eyesmag.com/content/uploads/posts/2023/02/01/main-78a4be17-7f32-4801-b67a-90db5b811916.jpg"
											alt="#" class="man-img" />
										</a>
										</a>
									</div>
									<div class="alarm-right">
										<div class="alarm-id">
											<a href="#" class="alarm-font">hot_boy</a> 님이 회원님을 팔로우하기
											시작했습니다.
										</div>
									</div>
									<div class="delete-btn3">
										<div class="delete-btn2">
											<button class="alarm-btn">삭제</button>
										</div>
									</div>
								</div>

								<div class="search-man">
									<div class="man-left2">
										<a href="#">
										<a href="#"> <img
											src="https://cdn.eyesmag.com/content/uploads/posts/2023/02/01/main-78a4be17-7f32-4801-b67a-90db5b811916.jpg"
											alt="#" class="man-img" />
										</a>
										</a>
									</div>
									<div class="alarm-right">
										<div class="alarm-id">
											<a href="#" class="alarm-font">hot_boy</a> 님이 회원님을 팔로우하기
											시작했습니다.
										</div>
									</div>
									<div class="delete-btn3">
										<div class="delete-btn2">
											<button class="alarm-btn">삭제</button>
										</div>
									</div>
								</div>

								<div class="search-man">
									<div class="man-left2">
										<a href="#">
										<a href="#"> <img
											src="https://cdn.eyesmag.com/content/uploads/posts/2023/02/01/main-78a4be17-7f32-4801-b67a-90db5b811916.jpg"
											alt="#" class="man-img" />
										</a>
										</a>
									</div>
									<div class="alarm-right">
										<div class="alarm-id">
											<a href="#" class="alarm-font">hot_boy</a> 님이 회원님을 팔로우하기
											시작했습니다.
										</div>
									</div>
									<div class="delete-btn3">
										<div class="delete-btn2">
											<button class="alarm-btn">삭제</button>
										</div>
									</div>
								</div>
								<div>
									<h4 class="alarm-date2">이번달</h4>
								</div>
								<div class="new-alarm2">
									<div class="boxboxbox2">
										<div class="search-man">
											<div class="man-left2">
												<a href="#">
												<a href="#"> <img
													src="https://cdn.eyesmag.com/content/uploads/posts/2023/02/01/main-78a4be17-7f32-4801-b67a-90db5b811916.jpg"
													alt="#" class="man-img" />
												</a>
												</a>
											</div>
											<div class="alarm-right">
												<div class="alarm-id">
													<a href="#" class="alarm-font">hot_boy</a> 님이 회원님의 게시물에
													댓글을 달았습니다.
												</div>
											</div>
											<div class="delete-btn3">
												<div class="delete-btn2">
													<button class="alarm-btn">삭제</button>
												</div>
											</div>
										</div>

										<div class="search-man">
											<div class="man-left2">
												<a href="#">
												<a href="#"> <img
													src="https://cdn.eyesmag.com/content/uploads/posts/2023/02/01/main-78a4be17-7f32-4801-b67a-90db5b811916.jpg"
													alt="#" class="man-img" />
												</a>
												</a>
											</div>
											<div class="alarm-right">
												<div class="alarm-id">
													<a href="#" class="alarm-font">hot_boy</a> 님이 회원님의 게시물에
													댓글을 달았습니다.
												</div>
											</div>
											<div class="delete-btn3">
												<div class="delete-btn2">
													<button class="alarm-btn">삭제</button>
												</div>
											</div>
										</div>

										<div class="search-man">
											<div class="man-left2">
												<a href="#">
												<a href="#"> <img
													src="https://cdn.eyesmag.com/content/uploads/posts/2023/02/01/main-78a4be17-7f32-4801-b67a-90db5b811916.jpg"
													alt="#" class="man-img" />
												</a>
												</a>
											</div>
											<div class="alarm-right">
												<div class="alarm-id">
													<a href="#" class="alarm-font">hot_boy</a> 님이 회원님의 게시물에
													좋아요를 눌렀습니다.
												</div>
											</div>
											<div class="delete-btn3">
												<div class="delete-btn2">
													<button class="alarm-btn">삭제</button>
												</div>
											</div>
										</div>

										<div class="search-man">
											<div class="man-left2">
												<a href="#">
												<a href="#"> <img
													src="https://cdn.eyesmag.com/content/uploads/posts/2023/02/01/main-78a4be17-7f32-4801-b67a-90db5b811916.jpg"
													alt="#" class="man-img" />
												</a>
												</a>
											</div>
											<div class="alarm-right">
												<div class="alarm-id">
													<a href="#" class="alarm-font">hot_boy</a> 님이 회원님의 게시물에
													좋아요를 눌렀습니다.
												</div>
											</div>
											<div class="delete-btn3">
												<div class="delete-btn2">
													<button class="alarm-btn">삭제</button>
												</div>
											</div>
										</div>

										<div class="search-man">
											<div class="man-left2">
												<a href="#">
												<a href="#"> <img
													src="https://cdn.eyesmag.com/content/uploads/posts/2023/02/01/main-78a4be17-7f32-4801-b67a-90db5b811916.jpg"
													alt="#" class="man-img" />
												</a>
												</a>
											</div>
											<div class="alarm-right">
												<div class="alarm-id">
													<a href="#" class="alarm-font">hot_boy</a> 님이 회원님의 게시물에
													좋아요를 눌렀습니다.
												</div>
											</div>
											<div class="delete-btn3">
												<div class="delete-btn2">
													<button class="alarm-btn">삭제</button>
												</div>
											</div>
										</div>
									</div>
								</div>
							</div> -->
						</div>
					</div>
				</article>
				<!-- 알림창 -->
			</div>
		</div>

		<div id="main-footer">
			<footer>
				<div>
					<div class="footer-content">
						<h3>Cook Pang</h3>
						<p>콘텐츠의 저작권은 제공처 또는 코리아IT아카데미 에 있으며, 이를 무단 이용하는 경우 저작권법 등에 따라
							법적책임을 질 수 있습니다.</p>
					</div>
					<div class="footer-bottom">
						<p>
							copyright © <a href="#">Cookpang</a>
						</p>
						<div class="footer-menu">
							<ul class="f-menu">
								<li><a href="">Home</a></li>
								<li><a href="">About</a></li>
								<li><a href="">Contact</a></li>
								<li><a href="">Blog</a></li>
							</ul>
						</div>
					</div>
				</div>
			</footer>
		</div>
		<!-- 여기까지 -->
	</div>
	<script src="https://code.jquery.com/jquery-3.6.3.js"
		integrity="sha256-nQLuAZGRRcILA+6dMBOvcRh5Pe310sBpanc6+QBmyVM="
		crossorigin="anonymous"></script>
		
		 <script >
      
		let userNumber = "${sessionScope.userNumber}";
      </script>
	<script src="${pageContext.request.contextPath}/assets/js/main.js"></script>

</body>

</html>
````

</div>
</details>

## 📷 View
<details>
  <summary>imge</summary>
  <div markdown="">

<p align="center">
<img width="350" src="https://github.com/songjiho1/yumyumgood2/assets/126428486/604b201b-e14f-4f83-9e5c-dc762fda65a7">
</p>

</div>
</details>