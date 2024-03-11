INSERT INTO department (depcode, depname) VALUES 
(100, 'X'), 
(101, '인사'), 
(102, '유통'), 
(103, '영업'), 
(104, '생산'), 
(105, '재고');


INSERT INTO spot (spotcode, spotname) VALUES 
(100, 'X'), 
(101, '인턴'), 
(102, '사원'), 
(103, '주임'), 
(104, '대리'), 
(105, '과장'),
(106, '차장'),
(107, '부장'),
(108, '사장'),
(109, '회장');

INSERT INTO position (positioncode, positionname) VALUES 
(100, 'X'), 
(101, '인턴'), 
(102, '사원'), 
(103, '팀장'), 
(104, '파트장'), 
(105, '부점장'), 
(106, '점장'), 
(107, '지사장'), 
(108, '임원'), 
(109, '대표이사'); 

INSERT INTO employee (depart_id, spot_id, position_id, empadd, empdate, empmail, empname, empnum, empphone, empssn, password) VALUES 
(1, 2, 2, '수원시', '2024-02-13', 'asd@naver.com', '김세중', '2400001', '010-1234-1234', '940618', '$2a$10$3bTPWOK5IgcB5hiq5rmLoufBA7Kv/4qLO2vvycmkLwX1QXc7beoWK'),
(3, 4, 5, '서울시', '2024-03-01', 'qwe@gmail.com', '황정은', '2400002', '010-5678-5678', '930725', '$2a$10$3bTPWOK5IgcB5hiq5rmLoufBA7Kv/4qLO2vvycmkLwX1QXc7beoWK'),
(2, 6, 9, '인천시', '2024-03-15', 'zxc@naver.com', '김가을', '2400003', '010-9876-9876', '920830', '$2a$10$3bTPWOK5IgcB5hiq5rmLoufBA7Kv/4qLO2vvycmkLwX1QXc7beoWK'),
(4, 8, 3, '부산시', '2024-04-02', 'rty@gmail.com', '박준석', '2400004', '010-4321-4321', '910403', '$2a$10$3bTPWOK5IgcB5hiq5rmLoufBA7Kv/4qLO2vvycmkLwX1QXc7beoWK'),
(5, 10, 7, '대전시', '2024-04-20', 'fgh@naver.com', '박주성', '2400005', '010-8765-8765', '900610', '$2a$10$3bTPWOK5IgcB5hiq5rmLoufBA7Kv/4qLO2vvycmkLwX1QXc7beoWK'),
(6, 1, 10, '광주시', '2024-05-05', 'vbn@gmail.com', '문성빈', '2400006', '010-5432-5432', '890215', '$2a$10$3bTPWOK5IgcB5hiq5rmLoufBA7Kv/4qLO2vvycmkLwX1QXc7beoWK'),
(3, 3, 1, '대구시', '2024-05-18', 'uio@naver.com', '천준호', '2400007', '010-2109-2109', '880821', '$2a$10$3bTPWOK5IgcB5hiq5rmLoufBA7Kv/4qLO2vvycmkLwX1QXc7beoWK'),
(4, 5, 4, '울산시', '2024-06-10', 'nmv@gmail.com', '임지환', '2400008', '010-8765-8765', '870424', '$2a$10$3bTPWOK5IgcB5hiq5rmLoufBA7Kv/4qLO2vvycmkLwX1QXc7beoWK'),
(2, 7, 6, '창원시', '2024-06-25', 'wzx@naver.com', '이상효', '2400009', '010-5432-5432', '860103', '$2a$10$3bTPWOK5IgcB5hiq5rmLoufBA7Kv/4qLO2vvycmkLwX1QXc7beoWK'),
(5, 9, 8, '전주시', '2024-07-12', 'plk@gmail.com', '김선진', '2400010', '010-2109-2109', '850608', '$2a$10$3bTPWOK5IgcB5hiq5rmLoufBA7Kv/4qLO2vvycmkLwX1QXc7beoWK'),
(2, 10, 3, '제주시', '2024-07-28', 'vbn@naver.com', '이동규', '2400011', '010-8765-8765', '840212', '$2a$10$3bTPWOK5IgcB5hiq5rmLoufBA7Kv/4qLO2vvycmkLwX1QXc7beoWK'),
(4, 1, 7, '양산시', '2024-08-15', 'rty@gmail.com', '김예은', '2400012', '010-5432-5432', '830807', '$2a$10$3bTPWOK5IgcB5hiq5rmLoufBA7Kv/4qLO2vvycmkLwX1QXc7beoWK'),
(6, 3, 9, '강릉시', '2024-09-01', 'fgh@naver.com', '김영훈', '2400013', '010-2109-2109', '820412', '$2a$10$3bTPWOK5IgcB5hiq5rmLoufBA7Kv/4qLO2vvycmkLwX1QXc7beoWK'),
(2, 5, 2, '원주시', '2024-09-18', 'nmv@gmail.com', '박종현', '2400014', '010-8765-8765', '810123', '$2a$10$3bTPWOK5IgcB5hiq5rmLoufBA7Kv/4qLO2vvycmkLwX1QXc7beoWK'),
(4, 7, 5, '춘천시', '2024-10-05', 'plk@naver.com', '임호진', '2400015', '010-5432-5432', '800728', '$2a$10$3bTPWOK5IgcB5hiq5rmLoufBA7Kv/4qLO2vvycmkLwX1QXc7beoWK'),
(1, 9, 8, '경주시', '2024-10-22', 'asd@gmail.com', '서주완', '2400016', '010-2109-2109', '790303', '$2a$10$3bTPWOK5IgcB5hiq5rmLoufBA7Kv/4qLO2vvycmkLwX1QXc7beoWK'),
(3, 2, 6, '안동시', '2024-11-08', 'qwe@naver.com', '김태일', '2400017', '010-8765-8765', '780908', '$2a$10$3bTPWOK5IgcB5hiq5rmLoufBA7Kv/4qLO2vvycmkLwX1QXc7beoWK'),
(5, 4, 3, '포항시', '2024-11-25', 'zxc@gmail.com', '서예성', '2400018', '010-5432-5432', '770513', '$2a$10$3bTPWOK5IgcB5hiq5rmLoufBA7Kv/4qLO2vvycmkLwX1QXc7beoWK'),
(3, 6, 10, '구미시', '2024-12-12', 'uio@gmail.com', '조현주', '2400019', '010-2109-2109', '760118', '$2a$10$3bTPWOK5IgcB5hiq5rmLoufBA7Kv/4qLO2vvycmkLwX1QXc7beoWK'),
(5, 8, 1, '김천시', '2025-01-02', 'wzx@gmail.com', '서준하', '2400020', '010-8765-8765', '750723', '$2a$10$3bTPWOK5IgcB5hiq5rmLoufBA7Kv/4qLO2vvycmkLwX1QXc7beoWK'),
(1, 10, 10, '영주시', '2025-01-20', 'vbn@naver.com', '이충현', '2400021', '010-5432-5432', '740328', '$2a$10$3bTPWOK5IgcB5hiq5rmLoufBA7Kv/4qLO2vvycmkLwX1QXc7beoWK'),
(4, 1, 7, '문경시', '2025-02-06', 'rty@gmail.com', '김태우', '2400022', '010-2109-2109', '730903', '$2a$10$3bTPWOK5IgcB5hiq5rmLoufBA7Kv/4qLO2vvycmkLwX1QXc7beoWK'),
(6, 3, 10, '상주시', '2025-02-25', 'fgh@naver.com', '정지현', '2400023', '010-8765-8765', '720508', '$2a$10$3bTPWOK5IgcB5hiq5rmLoufBA7Kv/4qLO2vvycmkLwX1QXc7beoWK'),
(4, 5, 2, '경산시', '2025-03-16', 'nmv@gmail.com', '김민준', '2400024', '010-5432-5432', '710113', '$2a$10$3bTPWOK5IgcB5hiq5rmLoufBA7Kv/4qLO2vvycmkLwX1QXc7beoWK'),
(6, 7, 5, '경주시', '2025-04-05', 'plk@naver.com', '이지원', '2400025', '010-2109-2109', '700718', '$2a$10$3bTPWOK5IgcB5hiq5rmLoufBA7Kv/4qLO2vvycmkLwX1QXc7beoWK'),
(1, 9, 8, '김천시', '2025-04-25', 'asd@gmail.com', '김준혁', '2400026', '010-8765-8765', '690323', '$2a$10$3bTPWOK5IgcB5hiq5rmLoufBA7Kv/4qLO2vvycmkLwX1QXc7beoWK'),
(3, 2, 6, '구미시', '2025-05-15', 'qwe@naver.com', '박지민', '2400027', '010-5432-5432', '680928', '$2a$10$3bTPWOK5IgcB5hiq5rmLoufBA7Kv/4qLO2vvycmkLwX1QXc7beoWK'),
(5, 4, 3, '청주시', '2025-06-05', 'zxc@gmail.com', '이지훈', '2400028', '010-2109-2109', '670503', '$2a$10$3bTPWOK5IgcB5hiq5rmLoufBA7Kv/4qLO2vvycmkLwX1QXc7beoWK'),
(3, 6, 10, '제천시', '2025-06-28', 'uio@gmail.com', '최서연', '2400029', '010-8765-8765', '660118', '$2a$10$3bTPWOK5IgcB5hiq5rmLoufBA7Kv/4qLO2vvycmkLwX1QXc7beoWK'),
(2, 8, 1, '당진시', '2025-07-18', 'wzx@gmail.com', '김준서', '2400030', '010-5432-5432', '650723', '$2a$10$3bTPWOK5IgcB5hiq5rmLoufBA7Kv/4qLO2vvycmkLwX1QXc7beoWK');