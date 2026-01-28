const mysql = require('mysql2');

const db = mysql.createConnection({
  host: 'localhost',
  user: 'root',
  password: '',
  database: 'shopleft_database' 
});
db.connect((err) => 
    {function getAllUsers() {
  db.query('SELECT * FROM users', (err, results) => {
    if (err) throw err;
    console.log('USERS:', results);
  });
}
function getAllProducts() {
  db.query('SELECT * FROM products', (err, results) => {
    if (err) throw err;
    console.log('PRODUCTS:', results);
  });
}
function deleteProduct() {
  db.query(
    "DELETE FROM products WHERE product_code = 'baro1'",
    (err, results) => {
      if (err) {
        console.error(err);
        return;
      }
      console.log('DELETE RESULT:', results);
    }
  );
}
function insertProduct() {
  const product = {
    code: 'pap1',
    name: 'Pap & Wors',
    price: 29.99,
    quantity: 12
  };

  db.query(
    'INSERT INTO products VALUES (?, ?, ?, ?)',
    [product.code, product.name, product.price, product.quantity],
    (err, results) => {
      if (err) throw err;
      console.log('Product inserted:', results);
    }
  );
}
function updateProduct() {
  db.query(
    "UPDATE products SET product_price = 12.99 WHERE product_code = 'cola1'",
    (err, results) => {
      if (err) throw err;
      console.log('Product updated:', results);
    }
  );
}
function deleteProduct() {
  db.query(
    "DELETE FROM products WHERE product_code = 'baro1'",
    (err, results) => {
      if (err) {
        console.error(err);
        return;
      }
      console.log('DELETE RESULT:', results);
    }
  );
}
function insertProduct() {
  const product = {
    code: 'pap1',
    name: 'Pap & Wors',
    price: 29.99,
    quantity: 12
  };

  db.query(
    'INSERT INTO products (product_code, product_name, product_price, product_quantity) VALUES (?, ?, ?, ?)',
    [product.code, product.name, product.price, product.quantity],
    (err, results) => {
      if (err) {
        console.error(err);
        return;
      }
      console.log('INSERT RESULT:', results);
    }
  );
}

//insertProduct();
//getAllUsers();
//getAllProducts();
//deleteProduct();

  if (err) {
    console.error('Database connection failed:', err);
  } else {
    console.log('Connected to MySQL database ✅');
  }
});
