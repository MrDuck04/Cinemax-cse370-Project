# Movie Booking Project: 6-Hour Guide

**Stack:** PHP, MySQL (XAMPP), a little plain JavaScript. No ORM.
**Your features:** reviews and ratings, cancellation before screening, merchandise catalog.

## 1. Six-hour plan

| Time | Do this | You are done when |
|---|---|---|
| 0:00–0:45 | Setup (section 2) | `movies.php` opens in the browser |
| 0:45–1:45 | Read the SQL (sections 3 and 4) | You can explain primary and foreign keys |
| 1:45–2:00 | Share the repo and tasks (sections 7 and 8) | Teammates have cloned it |
| 2:00–3:15 | Reviews | You can add and update a review |
| 3:15–4:15 | Cancellation | A future booking cancels, a past one does not |
| 4:15–5:00 | Merchandise | Category links and search work |
| 5:00–6:00 | Test (section 9), style the pages, practise explaining | You can explain each query aloud |

## 2. Setup

1. Install XAMPP and start **Apache** and **MySQL**.
2. Make the folder `htdocs/movie` and put all the project files in it.
3. Open `http://localhost/phpmyadmin`, choose **Import**, and select `school.sql`.
4. Open `http://localhost/movie/movies.php`.

**Warning:** `school.sql` deletes and rebuilds the `school` database. If you already have a `school` database from Lab 4, export it first, or rename the database in both `school.sql` and `DBconnect.php`.

## 3. Database design

| Table | Primary key | Links to | Used by you for |
|---|---|---|---|
| user | user_id | | reviewer name |
| student, admin | user_id | user | |
| movies | movie_id | | reviews, prebuy cap |
| showtime | showtime_id | movies | "has it started?" |
| booking | booking_id | user, showtime | cancellation |
| booking_seat | booking_id + seat_no | booking | ticket count |
| review | user_id + movie_id | user, movies | reviews |
| merchandise | merch_id | | catalog |
| merch_order, order_item | order_id (+ merch_id) | user, merchandise | later |
| payment | payment_id | booking, merch_order | later |
| film_request, vote | request_id, (user_id + request_id) | user, movies | Farhan's voting |

**Add to both diagrams:** `category` (MERCHANDISE), `email` (USER), `genre` (MOVIES), `wallet_balance` (STUDENT). The last three are my suggested placement for your teammates' needs, so agree on them first.

**Group rules:**

- Booking status is exactly `confirmed` or `cancelled`.
- Seat display must count only `confirmed` bookings.
- `showtime.glasses_count` is the total. Glasses left = total minus glasses in confirmed bookings. Never subtract from the total, so cancelling needs no extra step.
- Prebuy means booking while the movie's status is `upcoming`. The sold count is calculated, never stored.

## 4. Schema

### `school.sql`

```sql
DROP DATABASE IF EXISTS school;
CREATE DATABASE school;
USE school;

CREATE TABLE user (
  user_id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(100) UNIQUE,
  password_hash VARCHAR(255) NOT NULL
);
CREATE TABLE student (
  user_id INT PRIMARY KEY,
  student_id VARCHAR(20) UNIQUE NOT NULL,
  university VARCHAR(100),
  wallet_balance DECIMAL(10,2) NOT NULL DEFAULT 0,
  FOREIGN KEY (user_id) REFERENCES user(user_id)
);
CREATE TABLE admin (
  user_id INT PRIMARY KEY,
  role VARCHAR(30),
  FOREIGN KEY (user_id) REFERENCES user(user_id)
);
CREATE TABLE movies (
  movie_id INT AUTO_INCREMENT PRIMARY KEY,
  title VARCHAR(150) NOT NULL,
  genre VARCHAR(50),
  duration INT,
  status VARCHAR(20) NOT NULL DEFAULT 'upcoming',
  prebuy_limit INT NOT NULL DEFAULT 1000
);
CREATE TABLE showtime (
  showtime_id INT AUTO_INCREMENT PRIMARY KEY,
  show_datetime DATETIME NOT NULL,
  glasses_count INT NOT NULL DEFAULT 0,
  location VARCHAR(100),
  hall_no VARCHAR(10),
  format VARCHAR(10),
  movie_id INT NOT NULL,
  FOREIGN KEY (movie_id) REFERENCES movies(movie_id)
);
CREATE TABLE booking (
  booking_id INT AUTO_INCREMENT PRIMARY KEY,
  status VARCHAR(20) NOT NULL DEFAULT 'confirmed',
  glasses_count INT NOT NULL DEFAULT 0,
  user_id INT NOT NULL,
  showtime_id INT NOT NULL,
  FOREIGN KEY (user_id) REFERENCES user(user_id),
  FOREIGN KEY (showtime_id) REFERENCES showtime(showtime_id)
);
CREATE TABLE booking_seat (
  booking_id INT,
  seat_no VARCHAR(5),
  PRIMARY KEY (booking_id, seat_no),
  FOREIGN KEY (booking_id) REFERENCES booking(booking_id)
);
CREATE TABLE review (
  user_id INT,
  movie_id INT,
  rating INT NOT NULL CHECK (rating BETWEEN 1 AND 5),
  comment VARCHAR(500),
  review_date DATE NOT NULL,
  PRIMARY KEY (user_id, movie_id),
  FOREIGN KEY (user_id) REFERENCES user(user_id),
  FOREIGN KEY (movie_id) REFERENCES movies(movie_id)
);
CREATE TABLE film_request (
  request_id INT AUTO_INCREMENT PRIMARY KEY,
  title VARCHAR(150) NOT NULL,
  request_date DATE,
  status VARCHAR(20) DEFAULT 'pending',
  user_id INT NOT NULL,
  movie_id INT NULL,
  FOREIGN KEY (user_id) REFERENCES user(user_id),
  FOREIGN KEY (movie_id) REFERENCES movies(movie_id)
);
CREATE TABLE vote (
  user_id INT,
  request_id INT,
  voted_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (user_id, request_id),
  FOREIGN KEY (user_id) REFERENCES user(user_id),
  FOREIGN KEY (request_id) REFERENCES film_request(request_id)
);
CREATE TABLE merchandise (
  merch_id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  category VARCHAR(20) NOT NULL,
  price DECIMAL(10,2) NOT NULL,
  stock_qty INT NOT NULL DEFAULT 0
);
CREATE TABLE merch_order (
  order_id INT AUTO_INCREMENT PRIMARY KEY,
  status VARCHAR(20) DEFAULT 'pending',
  user_id INT NOT NULL,
  FOREIGN KEY (user_id) REFERENCES user(user_id)
);
CREATE TABLE order_item (
  order_id INT,
  merch_id INT,
  quantity INT NOT NULL,
  PRIMARY KEY (order_id, merch_id),
  FOREIGN KEY (order_id) REFERENCES merch_order(order_id),
  FOREIGN KEY (merch_id) REFERENCES merchandise(merch_id)
);
CREATE TABLE payment (
  payment_id INT AUTO_INCREMENT PRIMARY KEY,
  amount DECIMAL(10,2) NOT NULL,
  transaction_ref VARCHAR(50),
  booking_id INT NULL UNIQUE,
  order_id INT NULL UNIQUE,
  FOREIGN KEY (booking_id) REFERENCES booking(booking_id),
  FOREIGN KEY (order_id) REFERENCES merch_order(order_id)
);

-- test data
INSERT INTO user VALUES (1, 'Test Student', 'test@uni.edu', 'temp');
INSERT INTO student VALUES (1, '2026001', 'XYZ University', 500);
INSERT INTO movies VALUES (1, 'Sample Movie One', 'Action', 120, 'showing', 1000);
INSERT INTO movies VALUES (2, 'Sample Movie Two', 'Drama', 100, 'upcoming', 1000);
INSERT INTO showtime VALUES (1, NOW() - INTERVAL 2 DAY, 50, 'Campus', '1', '2D', 1);
INSERT INTO showtime VALUES (2, NOW() + INTERVAL 5 DAY, 50, 'Campus', '2', '3D', 2);
INSERT INTO booking VALUES (1, 'confirmed', 0, 1, 1);
INSERT INTO booking VALUES (2, 'confirmed', 1, 1, 2);
INSERT INTO booking_seat VALUES (1, 'A1'), (2, 'B1');
INSERT INTO merchandise (name, category, price, stock_qty) VALUES
('Hero Figure', 'figure', 850, 10), ('Villain Mask', 'mask', 300, 25),
('Hero Costume', 'costume', 1500, 5), ('Logo Shirt', 'shirt', 450, 40);
```

The test user's password is a placeholder. Real registration must use `password_hash()` and `password_verify()`.

## 5. Your code

The pages follow your samples: `require_once`, `mysqli_query`, `isset($_POST[...])`, `header("Location: ...")`. To match your dashboard's look, wrap each page in its `<head>` and `<header>` and copy your `css/style.css`.

**Request flow:** page with a form → PHP file receives `$_POST` → SQL query → redirect back with a message.

### Shared files

### `DBconnect.php`

```php
<?php

$servername = "localhost";
$username = "root";
$password = "";
$dbname = "school";

//creating connection

$conn = new mysqli($servername, $username, $password);

//check connection 
if($conn->connect_error){
	die("Connection failed: " . $conn->connect_error);
	}
else{
	mysqli_select_db($conn, $dbname);
	// echo "Connection successful";
	}

?>
```

### `test_user.php`

```php
<?php
// TEMPORARY: remove this once signin.php sets $_SESSION['user_id']
session_start();
if(!isset($_SESSION['user_id'])){
	$_SESSION['user_id'] = 1;
}
?>
```

### `movies.php`

```php
<?php
require_once('DBconnect.php');
$sql = "SELECT m.movie_id, m.title, ROUND(AVG(r.rating), 1) AS avg_rating, COUNT(r.rating) AS total
        FROM movies m LEFT JOIN review r ON m.movie_id = r.movie_id
        GROUP BY m.movie_id, m.title";
$result = mysqli_query($conn, $sql);
?>
<h1>Movies</h1>
<table>
	<tr><th>Title</th><th>Rating</th><th>Reviews</th></tr>
<?php while($row = mysqli_fetch_assoc($result)){ ?>
	<tr>
		<td><a href="reviews.php?movie_id=<?php echo $row['movie_id']; ?>"><?php echo htmlspecialchars($row['title']); ?></a></td>
		<td><?php echo $row['avg_rating'] ?? '-'; ?></td>
		<td><?php echo $row['total']; ?></td>
	</tr>
<?php } ?>
</table>
<a href="my_bookings.php">My Bookings</a> | <a href="merchandise.php">Merchandise</a>
```

`LEFT JOIN` keeps movies that have no reviews. `AVG` and `GROUP BY` give one average per movie.

### Feature 1: Ratings and reviews

### `reviews.php`

```php
<?php
require_once('DBconnect.php');
$movie_id = isset($_GET['movie_id']) ? (int)$_GET['movie_id'] : 0;

$sql = "SELECT u.name, r.rating, r.comment, r.review_date
        FROM review r JOIN user u ON r.user_id = u.user_id
        WHERE r.movie_id = '$movie_id'
        ORDER BY r.review_date DESC";
$result = mysqli_query($conn, $sql);
?>
<h1>Reviews</h1>
<?php if(isset($_GET['msg'])){ ?>
	<p><?php echo htmlspecialchars($_GET['msg']); ?></p>
<?php } ?>

<?php while($row = mysqli_fetch_assoc($result)){ ?>
	<p>
		<b><?php echo htmlspecialchars($row['name']); ?></b>
		(<?php echo $row['rating']; ?>/5, <?php echo $row['review_date']; ?>)<br/>
		<?php echo htmlspecialchars($row['comment']); ?>
	</p>
<?php } ?>

<form action="insert_review.php" method="post">
	<input type="hidden" name="movie_id" value="<?php echo $movie_id; ?>">
	Rating (1-5): <input type="number" name="rating" min="1" max="5" required> <br/>
	Comment: <input type="text" name="comment" maxlength="500"> <br/>
	<input type="submit" value="Save Review">
</form>
<a href="movies.php">Back</a>
```

### `insert_review.php`

```php
<?php
require_once('DBconnect.php');
require_once('test_user.php');

if(isset($_POST['movie_id']) && isset($_POST['rating']) && isset($_POST['comment'])){
	$user_id = (int)$_SESSION['user_id'];
	$movie_id = (int)$_POST['movie_id'];
	$rating = (int)$_POST['rating'];
	$comment = mysqli_real_escape_string($conn, $_POST['comment']);

	if($rating < 1 || $rating > 5){
		header("Location: reviews.php?movie_id=$movie_id&msg=Rating must be 1 to 5");
		exit();
	}

	// only someone who has watched the movie can review it
	$check = "SELECT b.booking_id FROM booking b JOIN showtime s ON b.showtime_id = s.showtime_id
	          WHERE b.user_id = '$user_id' AND s.movie_id = '$movie_id'
	          AND b.status = 'confirmed' AND s.show_datetime < NOW()";
	$result = mysqli_query($conn, $check);

	if(mysqli_num_rows($result) == 0){
		header("Location: reviews.php?movie_id=$movie_id&msg=Watch the movie before reviewing");
		exit();
	}

	// one review per user per movie, a second one updates the first
	$sql = "INSERT INTO review VALUES('$user_id', '$movie_id', '$rating', '$comment', CURDATE())
	        ON DUPLICATE KEY UPDATE rating = '$rating', comment = '$comment', review_date = CURDATE()";
	mysqli_query($conn, $sql);
	header("Location: reviews.php?movie_id=$movie_id&msg=Review saved");
}
?>
```

- The check query allows a review only after a confirmed booking whose showtime has passed.
- `ON DUPLICATE KEY UPDATE` works because `(user_id, movie_id)` is the primary key.
- `(int)` and `mysqli_real_escape_string` stop typed text from changing the SQL.
- `htmlspecialchars` stops a comment from running as HTML or JavaScript.

### Feature 2: Cancellation

### `my_bookings.php`

```php
<?php
require_once('DBconnect.php');
require_once('test_user.php');
$user_id = (int)$_SESSION['user_id'];

$sql = "SELECT b.booking_id, b.status, m.title, s.show_datetime, s.show_datetime > NOW() AS upcoming
        FROM booking b
        JOIN showtime s ON b.showtime_id = s.showtime_id
        JOIN movies m ON s.movie_id = m.movie_id
        WHERE b.user_id = '$user_id'
        ORDER BY s.show_datetime DESC";
$result = mysqli_query($conn, $sql);
?>
<h1>My Bookings</h1>
<?php if(isset($_GET['msg'])){ ?>
	<p><?php echo htmlspecialchars($_GET['msg']); ?></p>
<?php } ?>
<table>
	<tr><th>Movie</th><th>Time</th><th>Status</th><th>Action</th></tr>
<?php while($row = mysqli_fetch_assoc($result)){ ?>
	<tr>
		<td><?php echo htmlspecialchars($row['title']); ?></td>
		<td><?php echo $row['show_datetime']; ?></td>
		<td><?php echo $row['status']; ?></td>
		<td>
		<?php if($row['status'] == 'confirmed' && $row['upcoming']){ ?>
			<form action="cancel_booking.php" method="post" onsubmit="return confirm('Cancel this booking?');">
				<input type="hidden" name="booking_id" value="<?php echo $row['booking_id']; ?>">
				<input type="submit" value="Cancel">
			</form>
		<?php } ?>
		</td>
	</tr>
<?php } ?>
</table>
<a href="movies.php">Back</a>
```

### `cancel_booking.php`

```php
<?php
require_once('DBconnect.php');
require_once('test_user.php');

if(isset($_POST['booking_id'])){
	$user_id = (int)$_SESSION['user_id'];
	$booking_id = (int)$_POST['booking_id'];

	// works only for your own booking, and only before the show starts
	$sql = "UPDATE booking b JOIN showtime s ON b.showtime_id = s.showtime_id
	        SET b.status = 'cancelled'
	        WHERE b.booking_id = '$booking_id' AND b.user_id = '$user_id'
	        AND b.status = 'confirmed' AND s.show_datetime > NOW()";
	mysqli_query($conn, $sql);

	if(mysqli_affected_rows($conn) > 0){
		header("Location: my_bookings.php?msg=Booking cancelled");
	}
	else{
		header("Location: my_bookings.php?msg=Cannot cancel this booking");
	}
}
?>
```

The button is hidden for past shows, but the real protection is the `WHERE` clause: your booking, still confirmed, and `show_datetime > NOW()`.

### Feature 3: Merchandise catalog

### `merchandise.php`

```php
<?php
require_once('DBconnect.php');
$category = isset($_GET['category']) ? mysqli_real_escape_string($conn, $_GET['category']) : '';

$sql = "SELECT * FROM merchandise";
if($category != ''){
	$sql = $sql . " WHERE category = '$category'";
}
$result = mysqli_query($conn, $sql);
?>
<h1>Merchandise</h1>
<a href="merchandise.php">All</a>
<a href="merchandise.php?category=figure">Figures</a>
<a href="merchandise.php?category=mask">Masks</a>
<a href="merchandise.php?category=costume">Costumes</a>
<a href="merchandise.php?category=shirt">Shirts</a>
<br/>
<input type="text" id="search" placeholder="Search by name">
<table>
	<thead><tr><th>Name</th><th>Category</th><th>Price</th><th>In Stock</th></tr></thead>
	<tbody id="items">
<?php while($row = mysqli_fetch_assoc($result)){ ?>
	<tr>
		<td><?php echo htmlspecialchars($row['name']); ?></td>
		<td><?php echo htmlspecialchars($row['category']); ?></td>
		<td><?php echo $row['price']; ?></td>
		<td><?php echo $row['stock_qty']; ?></td>
	</tr>
<?php } ?>
	</tbody>
</table>
<a href="movies.php">Back</a>

<script>
document.getElementById('search').addEventListener('input', function(){
	var text = this.value.toLowerCase();
	var rows = document.querySelectorAll('#items tr');
	for(var i = 0; i < rows.length; i++){
		var name = rows[i].cells[0].textContent.toLowerCase();
		rows[i].style.display = name.includes(text) ? '' : 'none';
	}
});
</script>
```

PHP filters by category using SQL. JavaScript only hides rows as you type.

## 6. Prebuy cap (give this to Ibnul)

Each movie allows 1,000 prebuy tickets. Booking code should call this before inserting.

### `prebuy_check.php`

```php
<?php
// returns true if $wanted more tickets fit under the movie's prebuy cap
function can_prebuy($conn, $movie_id, $wanted){
	$movie_id = (int)$movie_id;
	$result = mysqli_query($conn, "SELECT status, prebuy_limit FROM movies WHERE movie_id = '$movie_id'");
	$movie = mysqli_fetch_assoc($result);
	if(!$movie){
		return false;
	}
	if($movie['status'] != 'upcoming'){
		return true; // cap applies to prebuy only
	}
	$sql = "SELECT COUNT(*) AS sold FROM booking_seat bs
	        JOIN booking b ON bs.booking_id = b.booking_id
	        JOIN showtime s ON b.showtime_id = s.showtime_id
	        WHERE s.movie_id = '$movie_id' AND b.status = 'confirmed'";
	$row = mysqli_fetch_assoc(mysqli_query($conn, $sql));
	return $row['sold'] + $wanted <= $movie['prebuy_limit'];
}
?>
```

Use it like this: `if(!can_prebuy($conn, $movie_id, $number_of_seats)){ /* show "sold out" */ }`

Two people booking the very last seats at the same instant could both pass. For a course demo this is usually acceptable; a transaction with row locking fixes it.

## 7. Group tasks

| Member | Features | Also |
|---|---|---|
| Abror (you) | Reviews, cancellation, merchandise | Schema and repo owner |
| Farhan | Movie details, showtimes, voting, wallet and approval | Suggested: registration |
| Ibnul | Seats and booking, booking history, watch history | Suggested: login and logout |

Registration and login are unassigned in your list, so confirm the suggestion with the group. Login must set `$_SESSION['user_id']`. After that, replace `require_once('test_user.php')` with `session_start()` and a redirect to the sign-in page when no user is set.

## 8. Working across devices (GitHub)

1. Create a private repository and invite your teammates.
2. Each person clones it into `htdocs/movie`.
3. Before working: `git pull`
4. After working:

```
git add .
git commit -m "added review page"
git push
```

Git shares files, **not database rows**. When the schema changes, edit `school.sql`, push it, and tell everyone to import it again. That erases their local test data.

## 9. Test checklist

- [ ] Review Sample Movie One twice: one review remains, with the new text.
- [ ] Review Sample Movie Two: refused.
- [ ] My Bookings: cancel the Sample Movie Two booking.
- [ ] The Sample Movie One booking has no Cancel button.
- [ ] Merchandise: click Masks, then try the search box.

## 10. If something breaks

| Problem | Check |
|---|---|
| Connection failed | MySQL is running in XAMPP |
| Table doesn't exist | `school.sql` was imported |
| PHP code shows as text | Open through `http://localhost/`, not by double-clicking |
| Blank page after a form | The input `name` matches the `$_POST` key |

## 11. Learning, if time allows

Do your course's Lab 4 first. Then use the database and SQL parts of CS50 Web or any PHP and MySQL basics lesson. You do not need the whole series today.
