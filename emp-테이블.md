INSERT INTO hr_dto_dep (depcode, depname) VALUES
(101, '인사'),
(102, '품질'),
(103, '영업'),
(104, '생산'),
(105, '자재');

INSERT INTO hr_dto_emp ( depart_id, empspot, empdate, empmail, empname, empnum, empphone, empposition, empssn, empvaca, password)
VALUES 
( '101', '인턴', '2024-02-13', 'a@a.a', '김세중', '2400001', '010-1234-1234', '팀원', '940618', 15, '$2a$10$tbLpjbmAwUdeBUGiDh1aHefI5StYINOZG5p406I6r/iMIxEh6CMPy'),
( '102', '사원', '2024-02-14', 'b@b.b', '이지은', '2400002', '010-5678-5678', '대리', '950718', 10, '$2a$10$tbLpjbmAwUdeBUGiDh1aHefI5StYINOZG5p406I6r/iMIxEh6CMPy'),
( '103', '대리', '2024-02-15', 'c@c.c', '박철수', '2400003', '010-9876-9876', '과장', '960818', 20, '$2a$10$tbLpjbmAwUdeBUGiDh1aHefI5StYINOZG5p406I6r/iMIxEh6CMPy'),
( '104', '과장', '2024-02-16', 'd@d.d', '이미래', '2400004', '010-5432-5432', '부장', '970918', 25, '$2a$10$tbLpjbmAwUdeBUGiDh1aHefI5StYINOZG5p406I6r/iMIxEh6CMPy'),
( '105', '부장', '2024-02-17', 'e@e.e', '김영희', '2400005', '010-1234-5678', '인턴', '980101', 30, '$2a$10$tbLpjbmAwUdeBUGiDh1aHefI5StYINOZG5p406I6r/iMIxEh6CMPy'),
( '101', '인턴', '2024-02-18', 'f@f.f', '정민준', '2400006', '010-9876-5432', '팀원', '990202', 18, '$2a$10$tbLpjbmAwUdeBUGiDh1aHefI5StYINOZG5p406I6r/iMIxEh6CMPy'),
( '102', '사원', '2024-02-19', 'g@g.g', '박서영', '2400007', '010-1234-9876', '대리', '000303', 12, '$2a$10$tbLpjbmAwUdeBUGiDh1aHefI5StYINOZG5p406I6r/iMIxEh6CMPy'),
( '103', '대리', '2024-02-20', 'h@h.h', '이성우', '2400008', '010-5678-1234', '과장', '010404', 24, '$2a$10$tbLpjbmAwUdeBUGiDh1aHefI5StYINOZG5p406I6r/iMIxEh6CMPy'),
( '104', '과장', '2024-02-21', 'i@i.i', '김지연', '2400009', '010-9876-5432', '부장', '020505', 28, '$2a$10$tbLpjbmAwUdeBUGiDh1aHefI5StYINOZG5p406I6r/iMIxEh6CMPy'),
( '105', '부장', '2024-02-22', 'j@j.j', '박준호', '2400010', '010-1234-5678', '인턴', '030606', 22, '$2a$10$tbLpjbmAwUdeBUGiDh1aHefI5StYINOZG5p406I6r/iMIxEh6CMPy');
