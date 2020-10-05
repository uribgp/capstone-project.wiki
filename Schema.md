CREATE TABLE registered_user (
  id int  NOT NULL,
  login_id varchar(16),
  last_name varchar(255) NOT NULL,
  first_name varchar(255) NOT NULL,
  dob date NOT NULL,
  primary_email varchar(64) NOT NULL, 
  PRIMARY KEY (id)
) ;

CREATE TABLE project (
  id int  NOT NULL,
  owner_id int NOT NULL,
  organization_name varchar(255),
  title varchar(255) NOT NULL,
  category_id int NOT NULL,
  full_description text,
  vid_link varchar NOT NULL,
  funding_goal int(10) NOT NULL default 0,
  location varchar,
  project_image varchar,
  launch_date date,
  campaign_duration int NOT NULL,
  PRIMARY KEY (id),
  FOREIGN KEY (owner_id) REFERENCES registered_user(id),
  FOREIGN KEY (category_id) REFERENCES category(id)
) ;


CREATE TABLE pledge (
  id int  NOT NULL,
  project_id int NOT NULL,
  backer_id int NOT NULL,
  reward_id, 
  pledge_amount int(10) NOT NULL,
  pledge_date datetime NULL DEFAULT current_timestamp, 
  PRIMARY KEY (id),
  FOREIGN KEY (backer_id) REFERENCES registered_user(id),
  FOREIGN KEY (project_id) REFERENCES project(id),
) ;

CREATE TABLE rewards (
  reward_id int NOT NULL,
  project_id int NOT NULL,
  minimum_donation int NOT NULL,
  title varchar(50) NOT NULL,
  picture varchar,
  description varchar(1000) NOT NULL,
  delivery_month varchar NOT NULL,
  delivery_year int NOT NULL,
  FOREIGN KEY (project_id) REFERENCES project(id)
) ;

CREATE TABLE earned_rewards (
  project_id int NOT NULL,
  owner_id int NOT NULL,
  FOREIGN KEY (project_id) REFERENCES project(id)
  FOREIGN KEY (owner_id) REFERENCES registered_user(id),
) ;