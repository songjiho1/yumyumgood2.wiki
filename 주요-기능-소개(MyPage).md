# 📌 MyPage

## ✔️ 비밀번호 변경
* ajax를 이용한 비밀번호 변경 처리
* 비밀번호 유효성 검사
* 회원탈퇴 기능

## 💻 code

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

<details>
  <summary>PasswordEditController.java</summary>
  <div markdown="">

````java
package com.cookpang.app.user.profileEdit;

import java.io.IOException;

import javax.servlet.ServletException;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

//import org.apache.jasper.compiler.Node.ForwardAction;

import com.cookpang.app.Execute;
import com.cookpang.app.user.dao.UserDAO;
import com.cookpang.app.user.dto.UserDTO;
import com.cookpang.app.user.profileEdit.dao.ProfileEditDAO;
import com.mysql.cj.Session;

public class PasswordEditController implements Execute{
	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		ProfileEditDAO profileEditDAO = new ProfileEditDAO();
		UserDAO userDAO = new UserDAO();
		UserDTO userDTO = new UserDTO();
		UserDTO editDTO = null;
		
		int userNumber = (int)req.getSession().getAttribute("userNumber");
//		String userId = (String)req.getSession().getAttribute("userId");
		
		
		
//		String newPassword = userDTO.getUserPassword();
//		String newPassword = req.getParameter("userPassword");
//		if (newPassword != null) {
//		    // newPassword 값이 null이 아닐 때 실행할 코드
//			System.out.println("null이 아니지롱");
//			System.out.println(newPassword);
//		} else {
//		    // newPassword 값이 null일 때 실행할 코드
//			System.out.println("또 null이지롱");
//			System.out.println(newPassword);
//		}
		
//		String newPassword = req.getParameter("newPassword");
		
		userDTO.setUserPassword(req.getParameter("newPassword"));
		userDTO.setUserNumber(userNumber);
		
		
		profileEditDAO.editPassword(userDTO);
		
//		System.out.println(userDTO);
		
		req.setCharacterEncoding("utf-8");

		resp.sendRedirect("/user/login.us");
	}
}
````

</div>
</details>

<details>
  <summary>PasswordAjaxController.java</summary>
  <div markdown="">

````java
package com.cookpang.app.user.profileEdit;

import java.io.IOException;
import java.io.PrintWriter;
import java.util.List;

import javax.servlet.ServletException;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.cookpang.app.Execute;
import com.cookpang.app.user.dao.UserDAO;
import com.cookpang.app.user.dto.UserDTO;
import com.cookpang.app.user.profileEdit.dao.ProfileEditDAO;

public class PasswordAjaxController implements Execute{
	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		ProfileEditDAO editDAO = new ProfileEditDAO();
		UserDAO userDAO = new UserDAO();
		UserDTO userDTO = new UserDTO();
		
		String password = req.getParameter("password");
		int userNumber = (Integer)req.getSession().getAttribute("userNumber");
		
		userDTO.setUserPassword(password);
		userDTO.setUserNumber(userNumber);
		
		
		int result = editDAO.passwordOk(userDTO);
		
		resp.setContentType("text/html; charset=utf-8");
		PrintWriter out = resp.getWriter();
		out.print(result);
		
		
		
	}
}
````

</div>
</details>

<details>
  <summary>editProfile.js</summary>
  <div markdown="">

````javaScript
$('.box1').on('blur', function(){
	let password = $(this).val();
	console.log(password);
	
	$.ajax({
		url : '/user/passwordAjax.edit',
		type : 'get',
		data : {password : password},
		success : function(result){
			let msg = result == 1 ? "비밀번호가 일치합니다." : "비밀번호를 다시 확인해주세요";
			$('.pass-msg').text(msg);
		}
	});
});




/*$pwInput.on('blur', function(){
   if(regex.test(  $(this).val()   )){
      $checkPwMsg.html('<p style="color:green">사용가능한 비밀번호입니다.</p>');
   }else{
      $checkPwMsg.html("사용 불가능한 비밀번호입니다. <br>영어, 숫자, 특수문자를 포함하여 8글자 이상 작성하세요!");
   }
});
*/
	const regex = /^(?=.*[a-zA-Z])(?=.*\d)(?=.*[!@#$%^&*()_+])[a-zA-Z\d!@#$%^&*()_+]{8,}$/;
	
$(function() { 
  $("#password-form").submit(function(e) {
    e.preventDefault();

	let password1 = $("#password-form .box2").val();
    let password2 = $("#password-form .box3").val();
    let oldPassword = $("#password-form .box1").val();
    let $checkPwMsg = $(".password_check_msg2");
	
	if (!regex.test(password1)) {
      $checkPwMsg.html("사용 불가능한 비밀번호입니다. <br>영어, 숫자, 특수문자를 포함하여 8글자 이상 작성하세요!");
      return;
    } else if (password1 !== password2) {
      $(".password_check_msg").text('비밀번호를 확인해주세요');
      return;
    } else if (oldPassword === password1) {
      $(".password_check_msg2").text('이전 비밀번호와 동일합니다. 다른 비밀번호를 입력해주세요.');
      return;
    }

    this.submit();
	
  });
});





//회원 삭제
$('.goodbye-btn').on('click', function(){
   
   if (window.confirm('정말 탈퇴하시겠습니까?')){
       window.location.href = "/user/Delete.edit";
   }
   else{
   }
});
````

</div>
</details>

<details>
  <summary>editProfile.jsp</summary>
  <div markdown="">

````jsp
<div class="eidt-password-box">
						<!-- 모달 열기 버튼 -->
						<button onclick="openModal()" class="eidt-modal">비밀번호 변경</button>

						<!-- 모달 창 -->
						 <form action="${pageContext.request.contextPath}/user/passwordEdit.edit" method = "post"
						 id="password-form">
							<div id="myModal" class="modal">
								<div class="modal-content">
									<span class="close">&times;</span>
									<div class="main">
										<div class="main-page">
											<div class="password-name">
												<h3>비밀번호 변경</h3>
											</div>
											<div class="password-text">
												<p>누군가 엑세스 권한을 얻으려고 시도중인 경우 계정을 보호하기 위해 이 세션을 제외한 모든
													세션에서 로그아웃됩니다.</p>
												<br>
												<p>비밀번호는 8자 이상이어야 하고 숫자, 영문, 특수기호(!$@%)의 조합을 포함해야 합니다.</p>
											</div>
											<div class="now-password-box">
												<input type="password" class="box1" placeholder="현재 비밀번호" required/>
											</div>
											<span class="pass-msg"></span>
											<div class="new-password-box">
												<input type="password" name="newPassword" class="box2" id ="box2" placeholder="새 비밀번호" required/>
											</div>
											<span class="password_check_msg2"></span>
											<div class="agian-password-box">
												<input type="password" name="newPassword2" class="box3" id ="box3" placeholder="새 비밀번호 재입력" required/>
											</div>
											<span class="password_check_msg"></span>
											<div class="no-password">
												<a
													href="${pageContext.request.contextPath}/user/findPassword.us"
													class="box4">비밀번호를 잊으셨나요?</a>
											</div>
											<div class="changeok-btn">
												<button type="submit" class="box5" value="#">비밀번호
													변경</button>
											</div>

										</div>
									</div>
								</div>
							</div>
						</form>
					</div>
						
					<div class="goodbye-box">
					 <button type="button" class="goodbye-btn">회원 탈퇴</button>
										
				<!-- 		<a href="#" class="goodbye-btn">회원탈퇴</a> -->
					</div>
````

</div>
</details>

## 📷 View
<details>
  <summary>imge</summary>
  <div markdown="">

<p align="center">
<img width="350" src="https://github.com/songjiho1/yumyumgood2/assets/126428486/4607d5e6-e076-430c-a078-5d73b1b8d641">
</p>

</div>
</details>