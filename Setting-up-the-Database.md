# Setting up the Database (DB)

## Create an environment variable file (.env)

In the flask-server folder create .env file with `LOCAL_CONNECTION_URL = 'Enter your connection string'`

## Creating the DB 

It will need these tables (written for SSMS):

```sql
-- communication_style table
CREATE TABLE communication_style (
    communication_style_id INT PRIMARY KEY IDENTITY(1,1),
    communication_channel NVARCHAR(50) NOT NULL
);
 
CREATE TABLE education (
    education_id INT PRIMARY KEY IDENTITY(1,1),
    level NVARCHAR(50) NOT NULL
);
 
CREATE TABLE age_range (
    age_range_id INT PRIMARY KEY IDENTITY(1,1),
    age_range_name NVARCHAR(50) NOT NULL,
    description NVARCHAR(50) NOT NULL 
);
 
CREATE TABLE persona (
    persona_id INT PRIMARY KEY IDENTITY(1,1),  
    name NVARCHAR(50) NOT NULL, 
    age_range_id INT NOT NULL,     
    gender NVARCHAR(50) NOT NULL,
    education_id INT NOT NULL,  
    thinking_style NVARCHAR(50) NOT NULL,  
    communication_style_id INT,  
    short_term_goal NVARCHAR(50),
    long_term_goal NVARCHAR(50),
    FOREIGN KEY (communication_style_id) REFERENCES communication_style(communication_style_id),
    FOREIGN KEY (age_range_id) REFERENCES age_range(age_range_id),
    FOREIGN KEY (education_id) REFERENCES education(education_id)
);
 
CREATE TABLE uploads (
    upload_id INT PRIMARY KEY IDENTITY(1,1),
    upload_text NVARCHAR(MAX),
    upload_url NVARCHAR(255),
    created_at DATETIME DEFAULT GETDATE()
);
 
CREATE TABLE users (
    id INT PRIMARY KEY IDENTITY(1,1),
    user_Ecode NVARCHAR(150) UNIQUE NOT NULL,
    user_name NVARCHAR(150) NOT NULL,
    user_lastname NVARCHAR(150) NOT NULL,
    password_hash NVARCHAR(150) NOT NULL
);

CREATE TABLE contacts (
    customer_id INT PRIMARY KEY IDENTITY(1,1),
    customer_name NVARCHAR(150) NOT NULL,
    customer_lastname NVARCHAR(150) NOT NULL,
    phone_number NVARCHAR(150) NOT NULL
);
```