# refacciones CREATE TABLE proveedores (
    id_proveedor INT PRIMARY KEY AUTO_INCREMENT,
    nombre VARCHAR(120) NOT NULL,
    telefono VARCHAR(20)
);

CREATE TABLE refacciones (
    id_refaccion INT PRIMARY KEY AUTO_INCREMENT,
    sku VARCHAR(50) UNIQUE NOT NULL,
    nombre VARCHAR(120) NOT NULL,
    marca_auto VARCHAR(80),
    stock INT NOT NULL DEFAULT 0,
    precio DECIMAL(10, 2) NOT NULL
);

CREATE TABLE catalogo_proveedores (
    id_proveedor INT,
    id_refaccion INT,
    costo_compra DECIMAL(10, 2) NOT NULL,
    PRIMARY KEY (id_proveedor, id_refaccion),
    FOREIGN KEY (id_proveedor) REFERENCES proveedores(id_proveedor),
    FOREIGN KEY (id_refaccion) REFERENCES refacciones(id_refaccion)
);
