# 📌 Main
## ✔️ 메인 페이지
* 헤드 부분 좋아요 순으로 랭킹 나열
* 메인화면 들어오면 랜덤으로 게시글 리스트 나열, 카테고리 누르면 카테고리별 리스트 나열
* 리스트 페이징 처리 
* 카테고리별 리스트 페이징 처리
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

