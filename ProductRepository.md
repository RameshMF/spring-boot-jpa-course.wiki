```java
package com.example.demo.repository;

import com.example.demo.entity.Product;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;

import java.util.List;

public interface ProductRepository extends JpaRepository<Product, Long> {

    @Query("SELECT p from Product p where " +
            "p.name LIKE CONCAT('%',:query,'%')" +
            "or p.description LIKE CONCAT('%',:query,'%')")
    List<Product> searchProducts(String query);
}

```