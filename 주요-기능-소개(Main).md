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
