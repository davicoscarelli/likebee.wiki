<p align="center">
  <img src="https://user-images.githubusercontent.com/48040161/89069876-642e0680-d34a-11ea-9528-1d3182e29c2f.png">
</p>

# Cloud

This part is responsible for organizing all the data provided by the HiveBins, which shows the locations that need more attention and awareness campaigns.

### Introduction

The code in the cloud is divided into two parts: API and Dashboard. The API is responsible for receiving all the data provided by the device and registering on our IBM Database. The Dashboard is an online platform where institutions and the government can see this data in real-time, helping the creation of better campaigns and public policies. The Dashboard can also be used by our crew, to monitor the condition of each HiveBin, making maintenance easier.

Contents:
 * Database
 * API
 * Dashboard

## Database

First, you need to install the database. We are using a SQL database on IBM Cloud, but for this demonstration, you can install it on your localhost. You can follow this tutorial to install phpMyAdmin with Xampp: [Tutorial](https://pureinfotech.com/install-xampp-windows-10/)
After installing, open the phpMyAdmin and execute the following SQL query (This code is available on the repository as well): 
```
--Creating the Database
CREATE DATABASE  likebee

-- Creating the table responsible for login
CREATE TABLE login (
  id int NOT NULL,
  username nvarchar(255) NOT NULL,
  password nvarchar(255) NOT NULL,
) 

--Populating the table with some data examples
INSERT INTO login (id, username, password) VALUES
(1, 'davicoscarelli', 'pass123'),
(2, 'icarobaacelar', 'pass123');

-- Creating the table responsible for collecting the data of each HiveBin
CREATE TABLE markers (
  id int NOT NULL,
  username nvarchar(30) NOT NULL,
  name nvarchar(60) NOT NULL,
  address nvarchar(80) NOT NULL,
  lat float NOT NULL,
  lng float NOT NULL,
  amount nvarchar(30) NOT NULL
) 

--Populating the table with some data examples
INSERT INTO markers (id, username, name, address, lat, lng, amount) VALUES
(1, 'davicoscarelli', 'Parque do Coco', 'Av. Padre Antonio Tomas', -3.744249, -38.485546, '100'),
(2, 'davicoscarelli', 'Beira Mar', 'Av. Beira Mar, 3300-3400', -3.725489, -38.491486, '50'),
(3, 'davicoscarelli', 'North Shopping', 'Rod. Pres. Juscelino Kubitschek, 2410', -3.735872, -38.566483, '10'),
(4, 'davicoscarelli', 'Messejana', 'R. Taquatiara, 89-1 ', -3.830715, -38.500690, '200')

```
Now you should be ready to install the API and Dashboard.

## API

We created a Rest API to communicate with our database and insert all the data provided by the HiveBins. This is a PHP REST API the lightest way we found to create, read, update, or delete information on the database using the HTTP protocol.

The code below shows the database credentials and a method to get a database connection using PDO. It is located on the file `/config/database.php`:

```
<?php
    class Database{
        private $host = "localhost";
        private $db_name = "likebee";
        private $username = "likebee";
        private $password = "";
        public $conn;
    
        public function getConnection(){
    
            $this->conn = null;
    
            try{
                $this->conn = new PDO("mysql:host=" . $this->host . ";dbname=" . $this->db_name, $this->username, $this->password);
                $this->conn->exec("set names utf8");
            }catch(PDOException $exception){
                echo "Connection error: " . $exception->getMessage();
            }
    
            return $this->conn;
        }
    }
?>
```
The code below shows a class named Marker with several of its properties. It also shows a constructor method that will accept the database connection.

We will use this class to read, insert and update data on the database.

```
<?php
    class Marker{
    
        private $conn;
        private $table_name = "markers";
    
        public $id;
        public $username;
        public $address;
        public $lat;
        public $lng;
        public $amount;
        
        public function __construct($db){
            $this->conn = $db;
        }

        function read(){
  
            $query = "SELECT * FROM " . $this->table_name . ""
                        
            $stmt = $this->conn->prepare($query);
          
            $stmt->execute();
          
            return $stmt;
        }
        
        function update(){
    
            $query = "UPDATE
                        " . $this->table_name . "
                    SET
                        username = :username,
                        address = :address,
                        lat = :lat,
                        lng = :lng
                        amount = :amount
                    WHERE
                        id = :id";
        
            $stmt = $this->conn->prepare($query);
        
            $this->username=htmlspecialchars(strip_tags($this->username));
            $this->address=htmlspecialchars(strip_tags($this->address));
            $this->lat=htmlspecialchars(strip_tags($this->lat));
            $this->lng=htmlspecialchars(strip_tags($this->lng));
            $this->amount=htmlspecialchars(strip_tags($this->amount));
            $this->id=htmlspecialchars(strip_tags($this->id));
        
            $stmt->bindParam(':username', $this->username);
            $stmt->bindParam(':address', $this->address);
            $stmt->bindParam(':lat', $this->lat);
            $stmt->bindParam(':lng', $this->lng);
            $stmt->bindParam(':amount', $this->amount);
            $stmt->bindParam(':id', $this->id);
        
            if($stmt->execute()){
                return true;
            }
        
            return false;
        }
    }
?>
```