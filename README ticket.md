# 회원(Member)  
[pk] phon.no
   Member_name

# 티케트(ticket)
[pk]ticket_no
[Fk] phon.no
Momber_name
[Fk]극장(Theater)_
   + 상영관_Screen_id
   + 상영시간_ScreenPeriod
[Fk](위치)Location_id  


# 예매정보
[pk]예약id
[Fk]phon.no


# 극장(Theater)
[pk]극장(Theater_1) //_1~_10개 지점
담당자(Employee_id) //_id_1 담_당자 10명
극장_상영관_Screen_id //_1~3개
상영시간_ScreenPeriod


# 영화정보_movie_info
Movie_1, 총시간, 주연, 내용
Movie_2, 총시간, 주연, 내용
Movie_3, 총시간, 주연, 내용

# 좌석(예약상태)
[pk](위치)Location_id // 맨앞자리 ex_A1
(종류) type_R석  type_s석  type_d석
[Fk]극장_id
[Fk]상영관_id

# 관리자모드
[pk]관리자_id
[Fk]예약좌석 
 좌석_예약약상태표시