---
layout: unidad
slug: unidad-7
title: Bases de Datos orientadas a Clases y entidades.
description: Conexión con BD, persistencia de datos. Introducción a ORM (Hibernate) y JPA
asignatura: programacion
orden: 7
---

# Unidad {{page.order}}. {{page.title}}

## JDBC
- PostgreSQL

{% capture codigo %}
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <version>42.7.7</version>
</dependency>
{% endcapture %}

{% include editor-fijo.html
   archivo="pom.xml"
   codigo=codigo
%}

{% capture codigo %}
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class Main {

    public static void main(String[] args) {

        String url = "jdbc:postgresql://localhost:5432/school";
        String user = "postgres";
        String password = "1234";

        try (Connection connection =
                     DriverManager.getConnection(url, user, password)) {

            System.out.println("Connected to PostgreSQL!");
            System.out.println("Connection: " + connection);

        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
}
{% endcapture %}

{% include editor-fijo.html
   archivo="main.java"
   codigo=codigo
%}

{% capture codigo %}
String sql = "INSERT INTO students (name, age) VALUES (?, ?)";

PreparedStatement ps = conn.prepareStatement(sql);

ps.setString(1, "Alice");
ps.setInt(2, 20);

ps.executeUpdate();
{% endcapture %}

{% include editor-fijo.html
   archivo="insert.java"
   codigo=codigo
%}

{% capture codigo %}
String sql = "SELECT * FROM students";

Statement stmt = conn.createStatement();
ResultSet rs = stmt.executeQuery(sql);

while (rs.next()) {
    int id = rs.getInt("id");
    String name = rs.getString("name");
    int age = rs.getInt("age");

    System.out.println(id + " | " + name + " | " + age);
}
{% endcapture %}

{% include editor-fijo.html
   archivo="select.java"
   codigo=codigo
%}

## ORMs y JPA
- Introducción a un ORM (Hibernate)
- Introducción a JPA
