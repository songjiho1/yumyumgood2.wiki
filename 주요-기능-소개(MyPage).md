# 📌 MyPage

## ✔️ 비밀번호 변경
* ajax를 이용한 비밀번호 변경 처리
* 비밀번호 유효성 검사
* 회원탈퇴 기능

## code

<details>
  <summary>UserMapper.xml</summary>
  <div markdown="">

````xml
	<update id="editPassword" parameterType="userDTO">
		update tbl_user
		set user_password= #{userPassword}
		where user_number= #{userNumber}
		
	</update>
	
	<select id="passwordOk" resultType="_int" parameterType="userDTO">
	<!-- ajax 비밀번호 확인용 쿼리 -->
		select count(user_number) 
		from tbl_user tu 
		where user_number = #{userNumber} and user_password = #{userPassword}
	</select>
	
	<delete id="delete" parameterType="_int">
delete from tbl_user where user_number = #{userNumber};
</delete>
````

</div>
</details>

<details>
  <summary>ProfileEditFrontController.java</summary>
  <div markdown="">

````java
package com.cookpang.app.user.profileEdit;

import java.io.IOException;

import javax.servlet.ServletException;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.cookpang.app.user.profileImage.ProfileImageController;

public class ProfileEditFrontController extends HttpServlet{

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
		case "/user/profileEdit.edit" : 
			new ProfileSelectController().execute(req, resp);
			System.out.println("프로필 편집 불러오기 ");
			break;
		case "/user/passwordEdit.edit" :
			new PasswordEditController().execute(req, resp);
			break;
		case "/user/passwordAjax.edit" :
			new PasswordAjaxController().execute(req, resp);
			break;
			
		case "/user/Delete.edit" : 
			new ProfileDeleteController().execute(req, resp);
			System.out.println("회원 삭제 ");
			break;
    } 
  }
}
````

</div>
</details>
