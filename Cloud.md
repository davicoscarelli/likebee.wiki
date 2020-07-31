<p align="center">
  <img src="https://user-images.githubusercontent.com/48040161/89069876-642e0680-d34a-11ea-9528-1d3182e29c2f.png">
</p>

# Cloud

This part is responsible for organizing all the data provided by the HiveBins, which shows the locations that need more attention and awareness campaigns.

## Introduction

The code in the cloud is divided into two parts: API and Dashboard. The API is responsible for receiving all the data provided by the device and registering on our IBM Database. The Dashboard is an online platform where institutions and the government can see this data in real-time, helping the creation of better campaigns and public policies. The Dashboard can also be used by our crew, to monitor the condition of each HiveBin, making maintenance easier.

Contents:
 * [Database](https://github.com/davicoscarelli/likebee/wiki/Cloud#database)
 * [API](https://github.com/davicoscarelli/likebee/wiki/Cloud#api)
 * [Dashboard](https://github.com/davicoscarelli/likebee/wiki/Cloud#dashboard)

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

The code below shows the database credentials and a method to get a database connection using PDO. This code is located on the file `/config/database.php`.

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

We will use this class to read and update data on the database. This code is located on the file `/models/markers.php`.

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
Now we create the controllers for reading and updating the data.

**Read** - Code founded in `marker/read.php`

```
<?php

header("Access-Control-Allow-Origin: *");
header("Content-Type: application/json; charset=UTF-8");

include_once '../config/database.php';
include_once '../models/markers.php';
  
$datasbase = new Database();
$db = $database->getConnection();
  
$marker = new Marker($db);

$stmt = $marker->read();
$num = $stmt->rowCount();
  
if($num>0){
  
    $marker_arr=array();
    $marker_arr["records"]=array();
  
    while ($row = $stmt->fetch(PDO::FETCH_ASSOC)){

        extract($row);
        
        $marker_item=array(
            "id" => $id,
            "username" => $username,
            "address" => html_entity_decode($address),
            "lat" => $lat,
            "lng" => $lng,
            "amount" => $amount
        );
  
        array_push($marker_arr["records"], $marker_item);
    }
  
    http_response_code(200);
  
    echo json_encode($marker_arr);
}
else{
  
    http_response_code(404);
  
    echo json_encode(
        array("message" => "No markers found.")
    );
}
```

**Update** - Code founded in `marker/update.php`
```
<?php
    header("Access-Control-Allow-Origin: *");
    header("Content-Type: application/json; charset=UTF-8");
    header("Access-Control-Allow-Methods: POST");
    header("Access-Control-Max-Age: 3600");
    header("Access-Control-Allow-Headers: Content-Type, Access-Control-Allow-Headers, Authorization, X-Requested-With");
    
    include_once '../config/database.php';
    include_once '../models/marker.php';
    
    $database = new Database();
    $db = $database->getConnection();
    
    $marker = new Marker($db);
    
    $data = json_decode(file_get_contents("php://input"));
    
    $marker->id = $data->id;
    
    $marker->username = $data->username;
    $marker->address = $data->address;
    $marker->lat = $data->lat;
    $marker->lng = $data->lng;
    $marker->amount = $data->amount;

    if($marker->update()){
    
        http_response_code(200);
    
        echo json_encode(array("message" => "Marker was updated."));
    }
    
    else{
    
        http_response_code(503);
    
        echo json_encode(array("message" => "Unable to update marker."));
    }
?>
```

## Dashboard
This is our dashboard system using PHP, MySql, Session, HTML, and CSS on which users can log in to the main page, where all HiveBins data is shown on a map. Institutions can monitor the amount of garbage globally and in each region with this nice and clean interface.

First, we have the Session, a PHP code that connects with the database. It is located at `Dashboard/session.php`
```
<?php
$conn = mysqli_connect("localhost", "likebee", "", "likebee");
session_start();  
$user_check = $_SESSION['login_user']; 
$query_login = "SELECT username from login where username = '$user_check'"; 
$sql_login = mysqli_query($conn, $query_login); 
$login_row = mysqli_fetch_assoc($sql_login); 
$login_session = $login_row['username'];

$nothing = False;
$query_markers = "SELECT * from markers";
$sql_markers = mysqli_query($conn, $query_markers);
$name = array();
$m=0;
while ($markers_rows = mysqli_fetch_assoc($sql_markers)){
  if ($markers_rows['username'] == $login_session){
	$name[$m] = $markers_rows['name'];
	$Id_marker[$m] = $markers_rows['id'];
	$m=$m+1;
	}
  else{
  	$nothing = True;
  }

}

?>
```
Then we have 3 controllers. Login, Logout, and Markers, located at `login.php`, `logout.php`, and `markers.php` respectively. They are responsible for making the CRUD of the data, as well as validate the user credentials.

The Login Controller:
```
<?php
include('session.php'); 
session_start();  
$error = '';  
if (isset($_POST['submit'])) { 
if (empty($_POST['username']) || empty($_POST['password'])) { 
$error = "Username or Password is invalid"; 
} 
else{ 

$username = $_POST['username']; 
$password = $_POST['password']; 
 
$query = "SELECT username, password from login where username=? AND password=? LIMIT 1"; 

$stmt = $conn->prepare($query); 
$stmt->bind_param("ss", $username, $password); 
$stmt->execute(); 
$stmt->bind_result($username, $password); 
$stmt->store_result(); 
if($stmt->fetch()) {
$_SESSION['login_user'] = $username; 
header("location: profile.php");  
} 
else { 
$error = "Username or Password is invalid"; 
} 
mysqli_close($conn); 
} 
}
?>
```

The Logout Controller:
```
<?php
session_start(); 
if(session_destroy()){
header("Location: index.php"); 
}
?>
```

The Marker Controller:
```
<?php
require("session.php");

function parseToXML($htmlStr)
{
    $xmlStr=str_replace('<','&lt;',$htmlStr);
    $xmlStr=str_replace('>','&gt;',$xmlStr);
    $xmlStr=str_replace('"','&quot;',$xmlStr);
    $xmlStr=str_replace("'",'&#39;',$xmlStr);
    $xmlStr=str_replace("&",'&amp;',$xmlStr);
    return $xmlStr;
}

$query = "SELECT * FROM markers";
$result = mysqli_query($conn, $query);

header("Content-type: text/xml");


echo '<markers>';

while ($row = mysqli_fetch_assoc($result)){
      
  if ($row['username'] == $login_session){
    echo '<marker ';
    echo 'id="' . $row['id'] . '" ';
    echo 'name="' . parseToXML($row['name']) . '" ';
    echo 'address="' . parseToXML($row['address']) . '" ';
    echo 'lat="' . $row['lat'] . '" ';
    echo 'lng="' . $row['lng'] . '" ';
    echo 'type="' . $row['type'] . '" ';
    echo '/>';
  }
  
}

echo '</markers>';

?>
```
Since now we have all the back-end set, we can interact with the user with the login page and the profile page, built with PHP and HTML.

The Login Page shows the fields for the user and calls the controller Login. It is located in the file `index.php`. 
```

<?php
include('login.php'); 
if(isset($_SESSION['login_user'])){
header("location: profile.php"); 
}
?> 
<!DOCTYPE html>
<html>
<head>
  <title>LikeBee - Login</title>
  <link href="style.css" rel="stylesheet" type="text/css">
</head>
<body>
 <div id="login">
  <h2>LikeBee - Dashboard</h2>
  <form action="" method="post">
   <label>username :</label>
   <input id="name" name="username" placeholder="username" type="text">
   <label>password :</label>
   <input id="password" name="password" placeholder="**********" type="password"><br><br>
   <input name="submit" type="submit" value=" Login ">
   <span><?php echo $error; ?></span>
  </form>
 </div>
</body>
</html>
```
How it looks:
<p align="center">
  <img src="https://user-images.githubusercontent.com/48040161/89088359-2f33ab00-d36e-11ea-8c70-1694cb480514.png">
</p>

Then, the Dashboard Page shows the interface where the user can interact with the data within a map. It is located in the file `profile.php`. 
We are not showing the code here because it is quite big. But this is how it looks:

<p align="center">
  <img src="https://user-images.githubusercontent.com/48040161/89088359-2f33ab00-d36e-11ea-8c70-1694cb480514.png">
</p>

