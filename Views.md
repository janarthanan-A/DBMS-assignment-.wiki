 CREATE TABLE home ( id INT, column1 VARCHAR(50), column2 VARCHAR(50), status VARCHAR(10) );
INSERT INTO home (id, column1, column2, status) VALUES (1, 'Kannan', 'New York', 'active'), (2, 'Dharshan', 'Los Angeles', 'inactive'), (3, 'Vishnu', 'Chicago', 'active');
SELECT * FROM home;



CREATE VIEW active_home_view AS SELECT id, column1, column2 FROM home WHERE status = 'active'; SELECT * FROM active_home_view;