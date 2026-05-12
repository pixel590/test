# Структура проекта

```
mysql/
├── 01-init-db.sql
├── 02-fix-connect.sql
├── 02-fix-db-note2.sql
├── 03-data.sql
├── 04-film-data.sql
└── 05-sessions-data.sql
```

# Содержимое файлов

---

### `01-init-db.sql`

```sql
-- 1. НЕЗАВИСИМЫЕ ТАБЛИЦЫ
CREATE TABLE roles (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50) NOT NULL UNIQUE,
    permissions JSON NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB;

CREATE TABLE movies (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    original_title VARCHAR(255),
    description TEXT,
    duration_minutes INT NOT NULL,
    age_rating ENUM('0+', '6+', '12+', '16+', '18+') NOT NULL,
    release_date DATE NOT NULL,
    tmdb_id BIGINT UNIQUE,
    status ENUM('active', 'archived', 'draft') DEFAULT 'draft',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
) ENGINE=InnoDB;

CREATE TABLE halls (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL UNIQUE,
    schema_json JSON NOT NULL,
    status ENUM('active', 'maintenance', 'closed', 'archived') DEFAULT 'active',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB;

CREATE TABLE seat_types (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50) NOT NULL UNIQUE,
    description VARCHAR(255)
) ENGINE=InnoDB;

CREATE TABLE promocodes (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    code VARCHAR(50) NOT NULL UNIQUE,
    discount_percentage DECIMAL(5, 2),
    discount_fixed DECIMAL(10, 2),
    valid_from DATETIME,
    valid_until DATETIME,
    usage_limit INT,
    used_count INT DEFAULT 0,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB;

-- 2. ТАБЛИЦЫ 2-ГО УРОВНЯ ЗАВИСИМОСТИ
CREATE TABLE users (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    role_id INT NOT NULL,
    email VARCHAR(255) UNIQUE,
    phone VARCHAR(20) UNIQUE,
    password_hash VARCHAR(255),
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    two_factor_secret VARCHAR(64),
    is_totp_enabled BOOLEAN DEFAULT FALSE,
    is_email_2fa_enabled BOOLEAN DEFAULT FALSE,
    is_phone_2fa_enabled BOOLEAN DEFAULT FALSE,
    failed_login_attempts INT DEFAULT 0,
    status ENUM('active', 'banned', 'pending') DEFAULT 'active',
    avatar_url VARCHAR(512) NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_users_role FOREIGN KEY (role_id) REFERENCES roles(id) ON DELETE RESTRICT
) ENGINE=InnoDB;

CREATE TABLE movie_media (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    movie_id BIGINT NOT NULL,
    media_type ENUM('poster', 'trailer', 'gallery_image') NOT NULL,
    url VARCHAR(512) NOT NULL,
    is_primary BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_media_movie FOREIGN KEY (movie_id) REFERENCES movies(id) ON DELETE CASCADE
) ENGINE=InnoDB;

CREATE TABLE seats (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    hall_id INT NOT NULL,
    seat_type_id INT NOT NULL,
    `row_number` INT NOT NULL,
    seat_number INT NOT NULL,
    x_coordinate INT,
    y_coordinate INT,
    status ENUM('active', 'broken', 'blocked') DEFAULT 'active',
    CONSTRAINT fk_seats_hall FOREIGN KEY (hall_id) REFERENCES halls(id) ON DELETE CASCADE,
    CONSTRAINT fk_seats_type FOREIGN KEY (seat_type_id) REFERENCES seat_types(id) ON DELETE RESTRICT,
    UNIQUE KEY unique_seat_in_hall (hall_id, `row_number`, seat_number)
) ENGINE=InnoDB;

CREATE TABLE sessions (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    movie_id BIGINT NOT NULL,
    hall_id INT NOT NULL,
    start_time DATETIME NOT NULL,
    end_time DATETIME NOT NULL,
    status ENUM('scheduled', 'sales_open', 'sales_closed', 'active', 'finished', 'cancelled') DEFAULT 'scheduled',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_sessions_movie FOREIGN KEY (movie_id) REFERENCES movies(id) ON DELETE RESTRICT,
    CONSTRAINT fk_sessions_hall FOREIGN KEY (hall_id) REFERENCES halls(id) ON DELETE RESTRICT
) ENGINE=InnoDB;

-- 3. ТАБЛИЦЫ 3-ГО УРОВНЯ ЗАВИСИМОСТИ
CREATE TABLE session_prices (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    session_id BIGINT NOT NULL,
    seat_type_id INT NOT NULL,
    price DECIMAL(10, 2) NOT NULL,
    CONSTRAINT fk_prices_session FOREIGN KEY (session_id) REFERENCES sessions(id) ON DELETE CASCADE,
    CONSTRAINT fk_prices_seat_type FOREIGN KEY (seat_type_id) REFERENCES seat_types(id) ON DELETE CASCADE,
    UNIQUE KEY unique_price_per_type (session_id, seat_type_id)
) ENGINE=InnoDB;

CREATE TABLE audit_logs (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT,
    action VARCHAR(100) NOT NULL,
    table_name VARCHAR(100) NOT NULL,
    record_id BIGINT,
    old_values JSON,
    new_values JSON,
    ip_address VARCHAR(45),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_audit_user FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE SET NULL
) ENGINE=InnoDB;

CREATE TABLE orders (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT,
    cashier_id BIGINT,
    promocode_id BIGINT,
    total_amount DECIMAL(10, 2) NOT NULL,
    discount_amount DECIMAL(10, 2) DEFAULT 0.00,
    final_amount DECIMAL(10, 2) NOT NULL,
    status ENUM('pending', 'paid', 'failed', 'cancelled', 'refunded') DEFAULT 'pending',
    payment_method ENUM('yoomoney', 'cash', 'card_terminal', 'mixed') NOT NULL,
    payment_transaction_id VARCHAR(255),
    guest_email VARCHAR(255),
    guest_phone VARCHAR(20),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_orders_user FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE SET NULL,
    CONSTRAINT fk_orders_cashier FOREIGN KEY (cashier_id) REFERENCES users(id) ON DELETE SET NULL,
    CONSTRAINT fk_orders_promo FOREIGN KEY (promocode_id) REFERENCES promocodes(id) ON DELETE SET NULL
) ENGINE=InnoDB;

-- 4. ТАБЛИЦЫ 4-ГО УРОВНЯ ЗАВИСИМОСТИ (Билеты и Платежи YooMoney)
CREATE TABLE tickets (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    uuid CHAR(36) NOT NULL UNIQUE,
    order_id BIGINT NOT NULL,
    session_id BIGINT NOT NULL,
    seat_id BIGINT NOT NULL,
    price DECIMAL(10, 2) NOT NULL,
    status ENUM('active', 'used', 'refund_pending', 'refunded', 'cancelled') DEFAULT 'active',
    scanned_at DATETIME,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_tickets_order FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
    CONSTRAINT fk_tickets_session FOREIGN KEY (session_id) REFERENCES sessions(id) ON DELETE RESTRICT,
    CONSTRAINT fk_tickets_seat FOREIGN KEY (seat_id) REFERENCES seats(id) ON DELETE RESTRICT,
    UNIQUE KEY unique_seat_per_session (session_id, seat_id)
) ENGINE=InnoDB;

CREATE TABLE payments (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    order_id BIGINT NOT NULL,
    yoomoney_payment_id CHAR(36) UNIQUE,
    idempotency_key CHAR(36) NOT NULL UNIQUE,
    amount DECIMAL(10, 2) NOT NULL,
    currency CHAR(3) DEFAULT 'RUB',
    status ENUM('pending', 'waiting_for_capture', 'succeeded', 'canceled') DEFAULT 'pending',
    payment_method_type VARCHAR(50),
    cancellation_reason VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_payments_order FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE RESTRICT
) ENGINE=InnoDB;

CREATE TABLE payment_history (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    payment_id BIGINT NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    status ENUM('pending', 'waiting_for_capture', 'succeeded', 'canceled') NOT NULL,
    payload JSON NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_payment_history_payment FOREIGN KEY (payment_id) REFERENCES payments(id) ON DELETE CASCADE
) ENGINE=InnoDB;

CREATE TABLE refunds (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    payment_id BIGINT NOT NULL,
    order_id BIGINT NOT NULL,
    yoomoney_refund_id CHAR(36) UNIQUE,
    idempotency_key CHAR(36) NOT NULL UNIQUE,
    amount DECIMAL(10, 2) NOT NULL,
    currency CHAR(3) DEFAULT 'RUB',
    status ENUM('pending', 'succeeded', 'canceled') DEFAULT 'pending',
    reason VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_refunds_payment FOREIGN KEY (payment_id) REFERENCES payments(id) ON DELETE RESTRICT,
    CONSTRAINT fk_refunds_order FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE RESTRICT
) ENGINE=InnoDB;

CREATE TABLE refund_history (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    refund_id BIGINT NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    status ENUM('pending', 'succeeded', 'canceled') NOT NULL,
    payload JSON NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_refund_history_refund FOREIGN KEY (refund_id) REFERENCES refunds(id) ON DELETE CASCADE
) ENGINE=InnoDB;

CREATE TABLE receipts (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    order_id BIGINT NOT NULL,
    payment_id BIGINT,
    refund_id BIGINT,
    `type` ENUM('payment', 'refund') NOT NULL,
    status ENUM('pending', 'succeeded', 'canceled', 'failed') DEFAULT 'pending',
    yoomoney_receipt_registration_status VARCHAR(50),
    fiscal_document_number VARCHAR(100),
    fiscal_storage_number VARCHAR(100),
    fiscal_attribute VARCHAR(100),
    fiscal_provider_id VARCHAR(100),
    registered_at DATETIME,
    customer_contact VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_receipts_order FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE RESTRICT,
    CONSTRAINT fk_receipts_payment FOREIGN KEY (payment_id) REFERENCES payments(id) ON DELETE SET NULL,
    CONSTRAINT fk_receipts_refund FOREIGN KEY (refund_id) REFERENCES refunds(id) ON DELETE SET NULL
) ENGINE=InnoDB;

CREATE TABLE receipt_items (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    receipt_id BIGINT NOT NULL,
    ticket_id BIGINT,
    description VARCHAR(255) NOT NULL,
    quantity DECIMAL(10, 3) DEFAULT 1.000,
    amount DECIMAL(10, 2) NOT NULL,
    vat_code INT NOT NULL,
    payment_subject VARCHAR(50) DEFAULT 'service',
    payment_mode VARCHAR(50) DEFAULT 'full_prepayment',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_receipt_items_receipt FOREIGN KEY (receipt_id) REFERENCES receipts(id) ON DELETE CASCADE,
    CONSTRAINT fk_receipt_items_ticket FOREIGN KEY (ticket_id) REFERENCES tickets(id) ON DELETE SET NULL
) ENGINE=InnoDB;


-- Жанры
CREATE TABLE genres (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50) NOT NULL UNIQUE
) ENGINE=InnoDB;

-- Связь фильмов и жанров (Многие-ко-многим)
CREATE TABLE movie_genres (
    movie_id BIGINT NOT NULL,
    genre_id INT NOT NULL,
    PRIMARY KEY (movie_id, genre_id),
    CONSTRAINT fk_movie_genres_movie FOREIGN KEY (movie_id) REFERENCES movies(id) ON DELETE CASCADE,
    CONSTRAINT fk_movie_genres_genre FOREIGN KEY (genre_id) REFERENCES genres(id) ON DELETE CASCADE
) ENGINE=InnoDB;

-- Персоналии (Актеры, Режиссеры и т.д.)
CREATE TABLE persons (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    patronymic VARCHAR(100) NULL,
    photo_url VARCHAR(512) NULL,
    photo_preview_url VARCHAR(512) NULL,
    bio TEXT,
    status ENUM('active', 'hidden', 'deleted') DEFAULT 'active',
    deleted_at TIMESTAMP NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB;

-- Съемочная группа (Привязка персоналий к фильмам с указанием роли)
CREATE TABLE movie_crew (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    movie_id BIGINT NOT NULL,
    person_id BIGINT NOT NULL,
    role VARCHAR(50) NOT NULL, -- 'режиссер', 'актер', 'сценарист' и т.д.
    CONSTRAINT fk_movie_crew_movie FOREIGN KEY (movie_id) REFERENCES movies(id) ON DELETE CASCADE,
    CONSTRAINT fk_movie_crew_person FOREIGN KEY (person_id) REFERENCES persons(id) ON DELETE CASCADE
) ENGINE=InnoDB;

-- Тарифы (Шаблоны цен для массовой генерации)
CREATE TABLE tariffs (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL UNIQUE,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB;

-- Цены внутри конкретного тарифа для разных типов мест
CREATE TABLE tariff_prices (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    tariff_id INT NOT NULL,
    seat_type_id INT NOT NULL,
    price DECIMAL(10, 2) NOT NULL,
    CONSTRAINT fk_tariff_prices_tariff FOREIGN KEY (tariff_id) REFERENCES tariffs(id) ON DELETE CASCADE,
    CONSTRAINT fk_tariff_prices_seat_type FOREIGN KEY (seat_type_id) REFERENCES seat_types(id) ON DELETE CASCADE,
    UNIQUE KEY unique_tariff_seat_type (tariff_id, seat_type_id)
) ENGINE=InnoDB;

-- Добавляем поля для Soft Delete, публикации и трейлеров
ALTER TABLE movies 
    MODIFY COLUMN status ENUM('draft', 'published', 'archived') DEFAULT 'draft',
    ADD COLUMN deleted_at TIMESTAMP NULL,
    ADD COLUMN published_at DATETIME NULL,
    ADD COLUMN trailer_youtube_url VARCHAR(255) NULL;

-- Обновляем статусы сеансов согласно новым требованиям
ALTER TABLE sessions 
    MODIFY COLUMN status ENUM('draft', 'published', 'cancelled', 'finished') DEFAULT 'draft';

-- Добавляем статус 'expired' для заказов, которые не оплатили за 15 минут
ALTER TABLE orders 
    MODIFY COLUMN status ENUM('pending', 'paid', 'failed', 'cancelled', 'refunded', 'expired') DEFAULT 'pending';

-- Добавляем ссылку на QR-код билета
ALTER TABLE tickets 
    ADD COLUMN qr_code_url VARCHAR(512) NULL;

-- Добавляем метаданные файлов для валидации и хранения превью (MinIO)
ALTER TABLE movie_media 
    ADD COLUMN mime_type VARCHAR(50) NULL,
    ADD COLUMN size_bytes INT NULL,
    ADD COLUMN preview_url VARCHAR(512) NULL;

-- ИНДЕКСЫ ДЛЯ ОПТИМИЗАЦИИ ПОИСКА И REDIS-КЭШИРОВАНИЯ
CREATE INDEX idx_sessions_times ON sessions(start_time, end_time);
CREATE INDEX idx_tickets_uuid ON tickets(uuid);
CREATE INDEX idx_orders_status ON orders(status);
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_phone ON users(phone);
CREATE INDEX idx_payments_yoomoney_id ON payments(yoomoney_payment_id);
CREATE INDEX idx_payments_status ON payments(status);
CREATE INDEX idx_refunds_yoomoney_id ON refunds(yoomoney_refund_id);
CREATE INDEX idx_receipts_status ON receipts(status);
CREATE INDEX idx_receipts_type ON receipts(`type`);
CREATE INDEX idx_movie_crew_role ON movie_crew(role);
CREATE INDEX idx_persons_name ON persons(last_name, first_name);
```

---

### `02-fix-connect.sql`

```sql

-- Вариант Б: Разрешить подключение с любого IP (символ %)
CREATE USER 'cinema user'@'%' IDENTIFIED BY 'ваш_пароль';
GRANT ALL PRIVILEGES ON *.* TO 'cinema user'@'%';

```

---

### `02-fix-db-note2.sql`

```sql
-- 1. Очистка таблицы MOVIES
-- Убираем лишнюю колонку трейлера (будем использовать таблицу movie_media)
ALTER TABLE movies DROP COLUMN trailer_youtube_url;

-- Добавляем даты начала и конца проката в кинотеатре
ALTER TABLE movies 
    ADD COLUMN rental_start_date DATE NULL,
    ADD COLUMN rental_end_date DATE NULL;


-- 2. Очистка таблицы HALLS
-- Убираем JSON схему, так как теперь всё берем из таблицы SEATS
ALTER TABLE halls DROP COLUMN schema_json;


-- 3. Связь СЕАНСОВ с ТАРИФАМИ
-- Добавляем колонку tariff_id, чтобы сеанс знал, по какому шаблону цен он создан
ALTER TABLE sessions 
    ADD COLUMN tariff_id INT NULL,
    ADD CONSTRAINT fk_sessions_tariff FOREIGN KEY (tariff_id) REFERENCES tariffs(id) ON DELETE SET NULL;


-- 4. Улучшение таблицы TICKETS
-- Добавляем поля для ссылок на сгенерированные файлы билетов
ALTER TABLE tickets 
    ADD COLUMN pdf_url VARCHAR(512) NULL,
    ADD COLUMN wallet_pass_url VARCHAR(512) NULL;


-- 5. Новая таблица для Очереди Уведомлений (для Cleanup Worker и Notification Engine)
CREATE TABLE notification_tasks (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT NOT NULL,
    order_id BIGINT NULL,
    type ENUM('ticket_pdf', 'session_reminder_1h', 'payment_failed') NOT NULL,
    scheduled_time DATETIME NOT NULL,
    status ENUM('pending', 'sent', 'failed') DEFAULT 'pending',
    error_log TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_notif_user FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
) ENGINE=InnoDB;

CREATE INDEX idx_notif_status ON notification_tasks(status, scheduled_time);
```

---

### `03-data.sql`

```sql
SET NAMES utf8mb4;

-- Блок 2: roles (отдельно)
INSERT INTO roles (name, permissions) VALUES 
('Пользователь', '{"can_buy": true}'),
('Администратор', '{"can_buy": true}');

-- Блок 3: halls (различные форматы залов)
INSERT INTO halls (name, status) VALUES 
('Зал 1: Стандарт', 'active'),
('Зал 2: VIP', 'active'),
('Зал 3: IMAX', 'active'),
('Зал 4: Малый зал', 'active'),
('Зал 5: Love Seat', 'active');

-- Блок 4: seats для Зала 1 (Стандарт) - 8 рядов по 12 мест
INSERT INTO seats (hall_id, seat_type_id, `row_number`, seat_number, x_coordinate, y_coordinate, status) VALUES
-- Ряд 1
(1, 1, 1, 1, 10, 100, 'active'),
(1, 1, 1, 2, 30, 100, 'active'),
(1, 1, 1, 3, 50, 100, 'active'),
(1, 1, 1, 4, 70, 100, 'active'),
(1, 1, 1, 5, 90, 100, 'active'),
(1, 1, 1, 6, 110, 100, 'active'),
(1, 1, 1, 7, 130, 100, 'active'),
(1, 1, 1, 8, 150, 100, 'active'),
(1, 1, 1, 9, 170, 100, 'active'),
(1, 1, 1, 10, 190, 100, 'active'),
(1, 1, 1, 11, 210, 100, 'active'),
(1, 1, 1, 12, 230, 100, 'active'),
-- Ряд 2
(1, 1, 2, 1, 10, 140, 'active'),
(1, 1, 2, 2, 30, 140, 'active'),
(1, 1, 2, 3, 50, 140, 'active'),
(1, 1, 2, 4, 70, 140, 'active'),
(1, 1, 2, 5, 90, 140, 'active'),
(1, 1, 2, 6, 110, 140, 'active'),
(1, 1, 2, 7, 130, 140, 'active'),
(1, 1, 2, 8, 150, 140, 'active'),
(1, 1, 2, 9, 170, 140, 'active'),
(1, 1, 2, 10, 190, 140, 'active'),
(1, 1, 2, 11, 210, 140, 'active'),
(1, 1, 2, 12, 230, 140, 'active'),
-- Ряд 3
(1, 1, 3, 1, 10, 180, 'active'),
(1, 1, 3, 2, 30, 180, 'active'),
(1, 1, 3, 3, 50, 180, 'active'),
(1, 1, 3, 4, 70, 180, 'active'),
(1, 1, 3, 5, 90, 180, 'active'),
(1, 1, 3, 6, 110, 180, 'active'),
(1, 1, 3, 7, 130, 180, 'active'),
(1, 1, 3, 8, 150, 180, 'active'),
(1, 1, 3, 9, 170, 180, 'active'),
(1, 1, 3, 10, 190, 180, 'active'),
(1, 1, 3, 11, 210, 180, 'active'),
(1, 1, 3, 12, 230, 180, 'active'),
-- Ряд 4
(1, 1, 4, 1, 10, 220, 'active'),
(1, 1, 4, 2, 30, 220, 'active'),
(1, 1, 4, 3, 50, 220, 'active'),
(1, 1, 4, 4, 70, 220, 'active'),
(1, 1, 4, 5, 90, 220, 'active'),
(1, 1, 4, 6, 110, 220, 'active'),
(1, 1, 4, 7, 130, 220, 'active'),
(1, 1, 4, 8, 150, 220, 'active'),
(1, 1, 4, 9, 170, 220, 'active'),
(1, 1, 4, 10, 190, 220, 'active'),
(1, 1, 4, 11, 210, 220, 'active'),
(1, 1, 4, 12, 230, 220, 'active'),
-- Ряд 5
(1, 1, 5, 1, 10, 260, 'active'),
(1, 1, 5, 2, 30, 260, 'active'),
(1, 1, 5, 3, 50, 260, 'active'),
(1, 1, 5, 4, 70, 260, 'active'),
(1, 1, 5, 5, 90, 260, 'active'),
(1, 1, 5, 6, 110, 260, 'active'),
(1, 1, 5, 7, 130, 260, 'active'),
(1, 1, 5, 8, 150, 260, 'active'),
(1, 1, 5, 9, 170, 260, 'active'),
(1, 1, 5, 10, 190, 260, 'active'),
(1, 1, 5, 11, 210, 260, 'active'),
(1, 1, 5, 12, 230, 260, 'active'),
-- Ряд 6
(1, 1, 6, 1, 10, 300, 'active'),
(1, 1, 6, 2, 30, 300, 'active'),
(1, 1, 6, 3, 50, 300, 'active'),
(1, 1, 6, 4, 70, 300, 'active'),
(1, 1, 6, 5, 90, 300, 'active'),
(1, 1, 6, 6, 110, 300, 'active'),
(1, 1, 6, 7, 130, 300, 'active'),
(1, 1, 6, 8, 150, 300, 'active'),
(1, 1, 6, 9, 170, 300, 'active'),
(1, 1, 6, 10, 190, 300, 'active'),
(1, 1, 6, 11, 210, 300, 'active'),
(1, 1, 6, 12, 230, 300, 'active'),
-- Ряд 7
(1, 1, 7, 1, 10, 340, 'active'),
(1, 1, 7, 2, 30, 340, 'active'),
(1, 1, 7, 3, 50, 340, 'active'),
(1, 1, 7, 4, 70, 340, 'active'),
(1, 1, 7, 5, 90, 340, 'active'),
(1, 1, 7, 6, 110, 340, 'active'),
(1, 1, 7, 7, 130, 340, 'active'),
(1, 1, 7, 8, 150, 340, 'active'),
(1, 1, 7, 9, 170, 340, 'active'),
(1, 1, 7, 10, 190, 340, 'active'),
(1, 1, 7, 11, 210, 340, 'active'),
(1, 1, 7, 12, 230, 340, 'active'),
-- Ряд 8
(1, 1, 8, 1, 10, 380, 'active'),
(1, 1, 8, 2, 30, 380, 'active'),
(1, 1, 8, 3, 50, 380, 'active'),
(1, 1, 8, 4, 70, 380, 'active'),
(1, 1, 8, 5, 90, 380, 'active'),
(1, 1, 8, 6, 110, 380, 'active'),
(1, 1, 8, 7, 130, 380, 'active'),
(1, 1, 8, 8, 150, 380, 'active'),
(1, 1, 8, 9, 170, 380, 'active'),
(1, 1, 8, 10, 190, 380, 'active'),
(1, 1, 8, 11, 210, 380, 'active'),
(1, 1, 8, 12, 230, 380, 'active');

-- Блок 5: seats для Зала 2 (VIP) - 6 рядов, VIP места в последних рядах
INSERT INTO seats (hall_id, seat_type_id, `row_number`, seat_number, x_coordinate, y_coordinate, status) VALUES
-- Ряд 1 (обычные)
(2, 1, 1, 1, 20, 100, 'active'),
(2, 1, 1, 2, 45, 100, 'active'),
(2, 1, 1, 3, 70, 100, 'active'),
(2, 1, 1, 4, 95, 100, 'active'),
(2, 1, 1, 5, 120, 100, 'active'),
(2, 1, 1, 6, 145, 100, 'active'),
(2, 1, 1, 7, 170, 100, 'active'),
(2, 1, 1, 8, 195, 100, 'active'),
(2, 1, 1, 9, 220, 100, 'active'),
-- Ряд 2 (обычные)
(2, 1, 2, 1, 20, 140, 'active'),
(2, 1, 2, 2, 45, 140, 'active'),
(2, 1, 2, 3, 70, 140, 'active'),
(2, 1, 2, 4, 95, 140, 'active'),
(2, 1, 2, 5, 120, 140, 'active'),
(2, 1, 2, 6, 145, 140, 'active'),
(2, 1, 2, 7, 170, 140, 'active'),
(2, 1, 2, 8, 195, 140, 'active'),
(2, 1, 2, 9, 220, 140, 'active'),
-- Ряд 3 (обычные)
(2, 1, 3, 1, 20, 180, 'active'),
(2, 1, 3, 2, 45, 180, 'active'),
(2, 1, 3, 3, 70, 180, 'active'),
(2, 1, 3, 4, 95, 180, 'active'),
(2, 1, 3, 5, 120, 180, 'active'),
(2, 1, 3, 6, 145, 180, 'active'),
(2, 1, 3, 7, 170, 180, 'active'),
(2, 1, 3, 8, 195, 180, 'active'),
(2, 1, 3, 9, 220, 180, 'active'),
-- Ряд 4 (VIP)
(2, 2, 4, 1, 20, 230, 'active'),
(2, 2, 4, 2, 50, 230, 'active'),
(2, 2, 4, 3, 80, 230, 'active'),
(2, 2, 4, 4, 110, 230, 'active'),
(2, 2, 4, 5, 140, 230, 'active'),
(2, 2, 4, 6, 170, 230, 'active'),
(2, 2, 4, 7, 200, 230, 'active'),
-- Ряд 5 (VIP)
(2, 2, 5, 1, 20, 280, 'active'),
(2, 2, 5, 2, 50, 280, 'active'),
(2, 2, 5, 3, 80, 280, 'active'),
(2, 2, 5, 4, 110, 280, 'active'),
(2, 2, 5, 5, 140, 280, 'active'),
(2, 2, 5, 6, 170, 280, 'active'),
(2, 2, 5, 7, 200, 280, 'active'),
-- Ряд 6 (VIP)
(2, 2, 6, 1, 20, 330, 'active'),
(2, 2, 6, 2, 50, 330, 'active'),
(2, 2, 6, 3, 80, 330, 'active'),
(2, 2, 6, 4, 110, 330, 'active'),
(2, 2, 6, 5, 140, 330, 'active'),
(2, 2, 6, 6, 170, 330, 'active'),
(2, 2, 6, 7, 200, 330, 'active');

-- Блок 6: seats для Зала 3 (IMAX) - 10 рядов по 16 мест
INSERT INTO seats (hall_id, seat_type_id, `row_number`, seat_number, x_coordinate, y_coordinate, status) VALUES
(3, 1, 1, 1, 5, 80, 'active'),
(3, 1, 1, 2, 25, 80, 'active'),
(3, 1, 1, 3, 45, 80, 'active'),
(3, 1, 1, 4, 65, 80, 'active'),
(3, 1, 1, 5, 85, 80, 'active'),
(3, 1, 1, 6, 105, 80, 'active'),
(3, 1, 1, 7, 125, 80, 'active'),
(3, 1, 1, 8, 145, 80, 'active'),
(3, 1, 1, 9, 165, 80, 'active'),
(3, 1, 1, 10, 185, 80, 'active'),
(3, 1, 1, 11, 205, 80, 'active'),
(3, 1, 1, 12, 225, 80, 'active'),
(3, 1, 1, 13, 245, 80, 'active'),
(3, 1, 1, 14, 265, 80, 'active'),
(3, 1, 1, 15, 285, 80, 'active'),
(3, 1, 1, 16, 305, 80, 'active'),
(3, 1, 2, 1, 5, 110, 'active'),
(3, 1, 2, 2, 25, 110, 'active'),
(3, 1, 2, 3, 45, 110, 'active'),
(3, 1, 2, 4, 65, 110, 'active'),
(3, 1, 2, 5, 85, 110, 'active'),
(3, 1, 2, 6, 105, 110, 'active'),
(3, 1, 2, 7, 125, 110, 'active'),
(3, 1, 2, 8, 145, 110, 'active'),
(3, 1, 2, 9, 165, 110, 'active'),
(3, 1, 2, 10, 185, 110, 'active'),
(3, 1, 2, 11, 205, 110, 'active'),
(3, 1, 2, 12, 225, 110, 'active'),
(3, 1, 2, 13, 245, 110, 'active'),
(3, 1, 2, 14, 265, 110, 'active'),
(3, 1, 2, 15, 285, 110, 'active'),
(3, 1, 2, 16, 305, 110, 'active'),
(3, 1, 3, 1, 5, 140, 'active'),
(3, 1, 3, 2, 25, 140, 'active'),
(3, 1, 3, 3, 45, 140, 'active'),
(3, 1, 3, 4, 65, 140, 'active'),
(3, 1, 3, 5, 85, 140, 'active'),
(3, 1, 3, 6, 105, 140, 'active'),
(3, 1, 3, 7, 125, 140, 'active'),
(3, 1, 3, 8, 145, 140, 'active'),
(3, 1, 3, 9, 165, 140, 'active'),
(3, 1, 3, 10, 185, 140, 'active'),
(3, 1, 3, 11, 205, 140, 'active'),
(3, 1, 3, 12, 225, 140, 'active'),
(3, 1, 3, 13, 245, 140, 'active'),
(3, 1, 3, 14, 265, 140, 'active'),
(3, 1, 3, 15, 285, 140, 'active'),
(3, 1, 3, 16, 305, 140, 'active'),
(3, 1, 4, 1, 5, 170, 'active'),
(3, 1, 4, 2, 25, 170, 'active'),
(3, 1, 4, 3, 45, 170, 'active'),
(3, 1, 4, 4, 65, 170, 'active'),
(3, 1, 4, 5, 85, 170, 'active'),
(3, 1, 4, 6, 105, 170, 'active'),
(3, 1, 4, 7, 125, 170, 'active'),
(3, 1, 4, 8, 145, 170, 'active'),
(3, 1, 4, 9, 165, 170, 'active'),
(3, 1, 4, 10, 185, 170, 'active'),
(3, 1, 4, 11, 205, 170, 'active'),
(3, 1, 4, 12, 225, 170, 'active'),
(3, 1, 4, 13, 245, 170, 'active'),
(3, 1, 4, 14, 265, 170, 'active'),
(3, 1, 4, 15, 285, 170, 'active'),
(3, 1, 4, 16, 305, 170, 'active'),
(3, 1, 5, 1, 5, 200, 'active'),
(3, 1, 5, 2, 25, 200, 'active'),
(3, 1, 5, 3, 45, 200, 'active'),
(3, 1, 5, 4, 65, 200, 'active'),
(3, 1, 5, 5, 85, 200, 'active'),
(3, 1, 5, 6, 105, 200, 'active'),
(3, 1, 5, 7, 125, 200, 'active'),
(3, 1, 5, 8, 145, 200, 'active'),
(3, 1, 5, 9, 165, 200, 'active'),
(3, 1, 5, 10, 185, 200, 'active'),
(3, 1, 5, 11, 205, 200, 'active'),
(3, 1, 5, 12, 225, 200, 'active'),
(3, 1, 5, 13, 245, 200, 'active'),
(3, 1, 5, 14, 265, 200, 'active'),
(3, 1, 5, 15, 285, 200, 'active'),
(3, 1, 5, 16, 305, 200, 'active'),
(3, 1, 6, 1, 5, 230, 'active'),
(3, 1, 6, 2, 25, 230, 'active'),
(3, 1, 6, 3, 45, 230, 'active'),
(3, 1, 6, 4, 65, 230, 'active'),
(3, 1, 6, 5, 85, 230, 'active'),
(3, 1, 6, 6, 105, 230, 'active'),
(3, 1, 6, 7, 125, 230, 'active'),
(3, 1, 6, 8, 145, 230, 'active'),
(3, 1, 6, 9, 165, 230, 'active'),
(3, 1, 6, 10, 185, 230, 'active'),
(3, 1, 6, 11, 205, 230, 'active'),
(3, 1, 6, 12, 225, 230, 'active'),
(3, 1, 6, 13, 245, 230, 'active'),
(3, 1, 6, 14, 265, 230, 'active'),
(3, 1, 6, 15, 285, 230, 'active'),
(3, 1, 6, 16, 305, 230, 'active'),
(3, 1, 7, 1, 5, 260, 'active'),
(3, 1, 7, 2, 25, 260, 'active'),
(3, 1, 7, 3, 45, 260, 'active'),
(3, 1, 7, 4, 65, 260, 'active'),
(3, 1, 7, 5, 85, 260, 'active'),
(3, 1, 7, 6, 105, 260, 'active'),
(3, 1, 7, 7, 125, 260, 'active'),
(3, 1, 7, 8, 145, 260, 'active'),
(3, 1, 7, 9, 165, 260, 'active'),
(3, 1, 7, 10, 185, 260, 'active'),
(3, 1, 7, 11, 205, 260, 'active'),
(3, 1, 7, 12, 225, 260, 'active'),
(3, 1, 7, 13, 245, 260, 'active'),
(3, 1, 7, 14, 265, 260, 'active'),
(3, 1, 7, 15, 285, 260, 'active'),
(3, 1, 7, 16, 305, 260, 'active'),
(3, 1, 8, 1, 5, 290, 'active'),
(3, 1, 8, 2, 25, 290, 'active'),
(3, 1, 8, 3, 45, 290, 'active'),
(3, 1, 8, 4, 65, 290, 'active'),
(3, 1, 8, 5, 85, 290, 'active'),
(3, 1, 8, 6, 105, 290, 'active'),
(3, 1, 8, 7, 125, 290, 'active'),
(3, 1, 8, 8, 145, 290, 'active'),
(3, 1, 8, 9, 165, 290, 'active'),
(3, 1, 8, 10, 185, 290, 'active'),
(3, 1, 8, 11, 205, 290, 'active'),
(3, 1, 8, 12, 225, 290, 'active'),
(3, 1, 8, 13, 245, 290, 'active'),
(3, 1, 8, 14, 265, 290, 'active'),
(3, 1, 8, 15, 285, 290, 'active'),
(3, 1, 8, 16, 305, 290, 'active'),
(3, 1, 9, 1, 5, 320, 'active'),
(3, 1, 9, 2, 25, 320, 'active'),
(3, 1, 9, 3, 45, 320, 'active'),
(3, 1, 9, 4, 65, 320, 'active'),
(3, 1, 9, 5, 85, 320, 'active'),
(3, 1, 9, 6, 105, 320, 'active'),
(3, 1, 9, 7, 125, 320, 'active'),
(3, 1, 9, 8, 145, 320, 'active'),
(3, 1, 9, 9, 165, 320, 'active'),
(3, 1, 9, 10, 185, 320, 'active'),
(3, 1, 9, 11, 205, 320, 'active'),
(3, 1, 9, 12, 225, 320, 'active'),
(3, 1, 9, 13, 245, 320, 'active'),
(3, 1, 9, 14, 265, 320, 'active'),
(3, 1, 9, 15, 285, 320, 'active'),
(3, 1, 9, 16, 305, 320, 'active'),
(3, 1, 10, 1, 5, 350, 'active'),
(3, 1, 10, 2, 25, 350, 'active'),
(3, 1, 10, 3, 45, 350, 'active'),
(3, 1, 10, 4, 65, 350, 'active'),
(3, 1, 10, 5, 85, 350, 'active'),
(3, 1, 10, 6, 105, 350, 'active'),
(3, 1, 10, 7, 125, 350, 'active'),
(3, 1, 10, 8, 145, 350, 'active'),
(3, 1, 10, 9, 165, 350, 'active'),
(3, 1, 10, 10, 185, 350, 'active'),
(3, 1, 10, 11, 205, 350, 'active'),
(3, 1, 10, 12, 225, 350, 'active'),
(3, 1, 10, 13, 245, 350, 'active'),
(3, 1, 10, 14, 265, 350, 'active'),
(3, 1, 10, 15, 285, 350, 'active'),
(3, 1, 10, 16, 305, 350, 'active');

-- Блок 7: seats для Зала 4 (Малый зал) - 4 ряда по 8 мест
INSERT INTO seats (hall_id, seat_type_id, `row_number`, seat_number, x_coordinate, y_coordinate, status) VALUES
(4, 1, 1, 1, 30, 120, 'active'),
(4, 1, 1, 2, 60, 120, 'active'),
(4, 1, 1, 3, 90, 120, 'active'),
(4, 1, 1, 4, 120, 120, 'active'),
(4, 1, 1, 5, 150, 120, 'active'),
(4, 1, 1, 6, 180, 120, 'active'),
(4, 1, 1, 7, 210, 120, 'active'),
(4, 1, 1, 8, 240, 120, 'active'),
(4, 1, 2, 1, 30, 180, 'active'),
(4, 1, 2, 2, 60, 180, 'active'),
(4, 1, 2, 3, 90, 180, 'active'),
(4, 1, 2, 4, 120, 180, 'active'),
(4, 1, 2, 5, 150, 180, 'active'),
(4, 1, 2, 6, 180, 180, 'active'),
(4, 1, 2, 7, 210, 180, 'active'),
(4, 1, 2, 8, 240, 180, 'active'),
(4, 1, 3, 1, 30, 240, 'active'),
(4, 1, 3, 2, 60, 240, 'active'),
(4, 1, 3, 3, 90, 240, 'active'),
(4, 1, 3, 4, 120, 240, 'active'),
(4, 1, 3, 5, 150, 240, 'active'),
(4, 1, 3, 6, 180, 240, 'active'),
(4, 1, 3, 7, 210, 240, 'active'),
(4, 1, 3, 8, 240, 240, 'active'),
(4, 1, 4, 1, 30, 300, 'active'),
(4, 1, 4, 2, 60, 300, 'active'),
(4, 1, 4, 3, 90, 300, 'active'),
(4, 1, 4, 4, 120, 300, 'active'),
(4, 1, 4, 5, 150, 300, 'active'),
(4, 1, 4, 6, 180, 300, 'active'),
(4, 1, 4, 7, 210, 300, 'active'),
(4, 1, 4, 8, 240, 300, 'active');

-- Блок 8: seats для Зала 5 (Love Seat) - 5 рядов, Love Seat места в центре
INSERT INTO seats (hall_id, seat_type_id, `row_number`, seat_number, x_coordinate, y_coordinate, status) VALUES
-- Ряд 1
(5, 1, 1, 1, 30, 100, 'active'),
(5, 1, 1, 2, 70, 100, 'active'),
(5, 1, 3, 3, 110, 100, 'active'),
(5, 1, 1, 4, 150, 100, 'active'),
(5, 1, 1, 5, 190, 100, 'active'),
(5, 1, 1, 6, 230, 100, 'active'),
-- Ряд 2
(5, 1, 2, 1, 30, 150, 'active'),
(5, 1, 2, 2, 70, 150, 'active'),
(5, 3, 2, 3, 110, 150, 'active'),
(5, 1, 2, 4, 150, 150, 'active'),
(5, 1, 2, 5, 190, 150, 'active'),
(5, 1, 2, 6, 230, 150, 'active'),
-- Ряд 3
(5, 1, 3, 1, 30, 200, 'active'),
(5, 1, 3, 2, 70, 200, 'active'),
(5, 3, 3, 3, 110, 200, 'active'),
(5, 3, 3, 4, 150, 200, 'active'),
(5, 1, 3, 5, 190, 200, 'active'),
(5, 1, 3, 6, 230, 200, 'active'),
-- Ряд 4
(5, 1, 4, 1, 30, 250, 'active'),
(5, 1, 4, 2, 70, 250, 'active'),
(5, 3, 4, 3, 110, 250, 'active'),
(5, 3, 4, 4, 150, 250, 'active'),
(5, 1, 4, 5, 190, 250, 'active'),
(5, 1, 4, 6, 230, 250, 'active'),
-- Love Seat ряд (сплошные двойные)
(5, 3, 5, 1, 40, 310, 'active'),
(5, 3, 5, 2, 90, 310, 'active'),
(5, 3, 5, 3, 140, 310, 'active'),
(5, 3, 5, 4, 190, 310, 'active');

-- Блок 9: tariffs (тарифы)
INSERT INTO tariffs (name, is_active) VALUES 
('Стандартный', 1),
('Утренний', 1),
('VIP-тариф', 1),
('Детский', 1),
('Пенсионный', 1);

-- Блок 10: tariff_prices (цены для разных типов мест)
INSERT INTO tariff_prices (tariff_id, seat_type_id, price) VALUES
-- Стандартный тариф
(1, 1, 250.00),
(1, 2, 500.00),
(1, 3, 700.00),
-- Утренний тариф (скидка)
(2, 1, 150.00),
(2, 2, 300.00),
(2, 3, 450.00),
-- VIP-тариф
(3, 1, 400.00),
(3, 2, 800.00),
(3, 3, 1100.00),
-- Детский тариф
(4, 1, 150.00),
(4, 2, 300.00),
(4, 3, 450.00),
-- Пенсионный тариф
(5, 1, 120.00),
(5, 2, 250.00),
(5, 3, 380.00); 
```

---

### `04-film-data.sql`

```sql
-- =====================================================
-- Добавление персон (Persons)
-- =====================================================
INSERT INTO persons (first_name, last_name, patronymic, photo_url, photo_preview_url, bio, status) VALUES
('Дени', 'Вильнёв', NULL, '/demo/persons/profile/1.webp', '/demo/persons/profile/1.webp', 'Канадский кинорежиссёр, сценарист и продюсер. Известен по фильмам "Прибытие", "Бегущий по лезвию 2049", "Дюна".', 'active'),
('Тимоти', 'Шаламе', NULL, '/demo/persons/profile/2.webp', '/demo/persons/profile/2.webp', 'Американский актёр. Номинант на премию «Оскар» за фильм «Король».', 'active'),
('Кристофер', 'Нолан', NULL, '/demo/persons/profile/3.webp', '/demo/persons/profile/3.webp', 'Британский и американский кинорежиссёр, сценарист и продюсер. Обладатель премии «Оскар».', 'active'),
('Киллиан', 'Мёрфи', NULL, '/demo/persons/profile/4.webp', '/demo/persons/profile/4.webp', 'Ирландский актёр. Исполнил главную роль в фильме "Оппенгеймер".', 'active'),
('Грета', 'Гервиг', NULL, '/demo/persons/profile/5.webp', '/demo/persons/profile/5.webp', 'Американская кинорежиссёр, сценаристка и актриса. Фильмы "Леди Бёрд", "Маленькие женщины", "Барби".', 'active'),
('Марго', 'Робби', NULL, '/demo/persons/profile/6.webp', '/demo/persons/profile/6.webp', 'Австралийская актриса и продюсер. Исполнила роль Барби в одноимённом фильме.', 'active'),
('Ридли', 'Скотт', NULL, '/demo/persons/profile/7.webp', '/demo/persons/profile/7.webp', 'Британский кинорежиссёр и продюсер. Создатель "Гладиатора", "Чужого", "Бегущего по лезвию".', 'active'),
('Пол', 'Мескал', NULL, '/demo/persons/profile/8.webp', '/demo/persons/profile/8.webp', 'Ирландский актёр. Исполнил главную роль в "Гладиаторе 2".', 'active'),
('Келли', 'Марсел', NULL, '/demo/persons/profile/9.webp', '/demo/persons/profile/9.webp', 'Американская сценаристка и продюсер. Соавтор сценария "Венома 3".', 'active'),
('Том', 'Харди', NULL, '/demo/persons/profile/10.webp', '/demo/persons/profile/10.webp', 'Британский актёр. Исполнитель роли Эдди Брока / Венома.', 'active'),
('Джордж', 'Миллер', NULL, '/demo/persons/profile/11.webp', '/demo/persons/profile/11.webp', 'Австралийский кинорежиссёр, сценарист и продюсер. Создатель серии "Безумный Макс".', 'active'),
('Аня', 'Тейлор-Джой', NULL, '/demo/persons/profile/12.webp', '/demo/persons/profile/12.webp', 'Американская и британская актриса. Исполнила роль Фуриосы.', 'active');

-- =====================================================
-- Добавление фильмов (Movies)
-- Актуальные фильмы с прокатом на 5 месяцев вперёд
-- =====================================================
INSERT INTO movies (title, original_title, description, duration_minutes, age_rating, release_date, tmdb_id, status, created_at, updated_at, deleted_at, published_at, rental_start_date, rental_end_date) VALUES
('Дюна: Часть вторая', 'Dune: Part Two', 'Продолжение эпической фантастической саги. Пол Атрейдес объединяется с фрименами, чтобы отомстить заговорщикам, уничтожившим его семью.', 166, '12+', '2024-02-28', 693134, 'published', NOW(), NOW(), NULL, NOW(), '2026-05-15', '2026-10-15'),
('Оппенгеймер', 'Oppenheimer', 'История американского физика Роберта Оппенгеймера, который руководил Манхэттенским проектом по созданию атомной бомбы.', 180, '16+', '2023-07-20', 872585, 'published', NOW(), NOW(), NULL, NOW(), '2026-05-15', '2026-10-15'),
('Барби', 'Barbie', 'Барби живёт в идеальном мире, но однажды у неё возникают мысли о смерти, и она отправляется в реальный мир.', 114, '12+', '2023-07-21', 346698, 'published', NOW(), NOW(), NULL, NOW(), '2026-05-15', '2026-10-15'),
('Гладиатор 2', 'Gladiator II', 'Продолжение легендарного фильма. Луций, племянник Коммода, становится гладиатором и борется за свободу Рима.', 150, '16+', '2024-11-15', 1076778, 'published', NOW(), NOW(), NULL, NOW(), '2026-05-15', '2026-10-15'),
('Веном: Последний танец', 'Venom: The Last Dance', 'Эдди Брок и Веном вынуждены бежать от преследования и принимать сложные решения.', 110, '16+', '2024-10-25', 1141096, 'published', NOW(), NOW(), NULL, NOW(), '2026-05-15', '2026-10-15'),
('Фуриоса: Хроники Безумного Макса', 'Furiosa: A Mad Max Saga', 'История воительницы Фуриосы до событий фильма "Безумный Макс: Дорога ярости".', 148, '18+', '2024-05-24', 1034541, 'published', NOW(), NOW(), NULL, NOW(), '2026-05-15', '2026-10-15');

-- =====================================================
-- Связи фильмов и съёмочной группы (movie_crew)
-- Для каждого фильма 1-2 персоны
-- =====================================================
INSERT INTO movie_crew (movie_id, person_id, role) VALUES
-- Дюна 2
(1, 1, 'режиссёр'),
(1, 2, 'актёр'),
-- Оппенгеймер
(2, 3, 'режиссёр'),
(2, 4, 'актёр'),
-- Барби
(3, 5, 'режиссёр'),
(3, 6, 'актёр'),
-- Гладиатор 2
(4, 7, 'режиссёр'),
(4, 8, 'актёр'),
-- Веном 3
(5, 9, 'сценарист'),
(5, 10, 'актёр'),
-- Фуриоса
(6, 11, 'режиссёр'),
(6, 12, 'актёр');

-- =====================================================
-- Медиа для фильмов (movie_media)
-- Постер, трейлер, 3 галерейных изображения (общие для всех)
-- =====================================================
-- Постеры (is_primary = true)
INSERT INTO movie_media (movie_id, media_type, url, is_primary, mime_type, size_bytes, preview_url) VALUES
(1, 'poster', '/demo/films/posters/1.webp', TRUE, 'image/webp', 245760, '/demo/films/posters/1.webp'),
(2, 'poster', '/demo/films/posters/2.webp', TRUE, 'image/webp', 256000, '/demo/films/posters/2.webp'),
(3, 'poster', '/demo/films/posters/3.webp', TRUE, 'image/webp', 238000, '/demo/films/posters/3.webp'),
(4, 'poster', '/demo/films/posters/4.webp', TRUE, 'image/webp', 262144, '/demo/films/posters/4.webp'),
(5, 'poster', '/demo/films/posters/5.webp', TRUE, 'image/webp', 251000, '/demo/films/posters/5.webp'),
(6, 'poster', '/demo/films/posters/6.webp', TRUE, 'image/webp', 248000, '/demo/films/posters/6.webp');

-- Трейлеры (один общий файл для всех)
INSERT INTO movie_media (movie_id, media_type, url, is_primary, mime_type, size_bytes, preview_url) VALUES
(1, 'trailer', '/demo/trailer/demo.mp4', FALSE, 'video/mp4', 15728640, NULL),
(2, 'trailer', '/demo/trailer/demo.mp4', FALSE, 'video/mp4', 15728640, NULL),
(3, 'trailer', '/demo/trailer/demo.mp4', FALSE, 'video/mp4', 15728640, NULL),
(4, 'trailer', '/demo/trailer/demo.mp4', FALSE, 'video/mp4', 15728640, NULL),
(5, 'trailer', '/demo/trailer/demo.mp4', FALSE, 'video/mp4', 15728640, NULL),
(6, 'trailer', '/demo/trailer/demo.mp4', FALSE, 'video/mp4', 15728640, NULL);

-- Галерейные изображения (3 штуки для каждого фильма, одинаковые для всех)
INSERT INTO movie_media (movie_id, media_type, url, is_primary, mime_type, size_bytes, preview_url) VALUES
(1, 'gallery_image', '/demo/img/default1.webp', FALSE, 'image/webp', 102400, '/demo/img/default1.webp'),
(1, 'gallery_image', '/demo/img/default2.webp', FALSE, 'image/webp', 112640, '/demo/img/default2.webp'),
(1, 'gallery_image', '/demo/img/default3.webp', FALSE, 'image/webp', 98304, '/demo/img/default3.webp'),
(2, 'gallery_image', '/demo/img/default1.webp', FALSE, 'image/webp', 102400, '/demo/img/default1.webp'),
(2, 'gallery_image', '/demo/img/default2.webp', FALSE, 'image/webp', 112640, '/demo/img/default2.webp'),
(2, 'gallery_image', '/demo/img/default3.webp', FALSE, 'image/webp', 98304, '/demo/img/default3.webp'),
(3, 'gallery_image', '/demo/img/default1.webp', FALSE, 'image/webp', 102400, '/demo/img/default1.webp'),
(3, 'gallery_image', '/demo/img/default2.webp', FALSE, 'image/webp', 112640, '/demo/img/default2.webp'),
(3, 'gallery_image', '/demo/img/default3.webp', FALSE, 'image/webp', 98304, '/demo/img/default3.webp'),
(4, 'gallery_image', '/demo/img/default1.webp', FALSE, 'image/webp', 102400, '/demo/img/default1.webp'),
(4, 'gallery_image', '/demo/img/default2.webp', FALSE, 'image/webp', 112640, '/demo/img/default2.webp'),
(4, 'gallery_image', '/demo/img/default3.webp', FALSE, 'image/webp', 98304, '/demo/img/default3.webp'),
(5, 'gallery_image', '/demo/img/default1.webp', FALSE, 'image/webp', 102400, '/demo/img/default1.webp'),
(5, 'gallery_image', '/demo/img/default2.webp', FALSE, 'image/webp', 112640, '/demo/img/default2.webp'),
(5, 'gallery_image', '/demo/img/default3.webp', FALSE, 'image/webp', 98304, '/demo/img/default3.webp'),
(6, 'gallery_image', '/demo/img/default1.webp', FALSE, 'image/webp', 102400, '/demo/img/default1.webp'),
(6, 'gallery_image', '/demo/img/default2.webp', FALSE, 'image/webp', 112640, '/demo/img/default2.webp'),
(6, 'gallery_image', '/demo/img/default3.webp', FALSE, 'image/webp', 98304, '/demo/img/default3.webp');
```

---

### `05-sessions-data.sql`

```sql
-- =====================================================
-- Заполнение таблицы sessions на месяц (30 дней)
-- Без коллизий: 4 сеанса в день в каждом зале
-- Период: с 2026-05-15 по 2026-06-14
-- =====================================================

SET @start_date = '2026-05-15';
SET @end_date   = '2026-06-14';
SET @cleaning   = 30; -- минут на уборку (не используется в расчёте, т.к. слоты уже с запасом)

-- Рекурсивно генерируем все дни указанного периода
WITH RECURSIVE dates AS (
    SELECT @start_date AS session_date
    UNION ALL
    SELECT DATE_ADD(session_date, INTERVAL 1 DAY)
    FROM dates
    WHERE session_date < @end_date
),
-- Временные слоты для каждого дня (начало сеанса)
time_slots AS (
    SELECT 1 AS slot_order, TIME('10:00:00') AS start_time
    UNION SELECT 2, TIME('13:30:00')
    UNION SELECT 3, TIME('17:00:00')
    UNION SELECT 4, TIME('20:30:00')
),
-- Все залы (активные, не архивные)
halls AS (
    SELECT id AS hall_id, name
    FROM halls
    WHERE status != 'archived'
),
-- Определяем фильм для каждой комбинации (дата, зал, слот)
-- Циклически: фильм = ((день_с_начала + номер_зала + номер_слота) % 6) + 1
-- Берём фильмы id 1..6 (оптимизм, что они существуют)
movies_cycle AS (
    SELECT 
        d.session_date,
        h.hall_id,
        ts.slot_order,
        ts.start_time,
        1 + (
            (DATEDIFF(d.session_date, @start_date) + h.hall_id + ts.slot_order)
            % 6
        ) AS movie_id
    FROM dates d
    CROSS JOIN halls h
    CROSS JOIN time_slots ts
)
-- Вставка сеансов
INSERT INTO sessions (movie_id, hall_id, tariff_id, start_time, end_time, status)
SELECT 
    mc.movie_id,
    mc.hall_id,
    1 AS tariff_id,                     -- Стандартный тариф (id 1)
    CONCAT(mc.session_date, ' ', mc.start_time) AS start_time,
    DATE_ADD(
        CONCAT(mc.session_date, ' ', mc.start_time),
        INTERVAL (SELECT duration_minutes FROM movies WHERE id = mc.movie_id) MINUTE
    ) AS end_time,
    'published' AS status
FROM movies_cycle mc
ORDER BY mc.session_date, mc.hall_id, mc.slot_order;

-- Проверка (можно закомментировать)
-- SELECT COUNT(*) AS total_sessions FROM sessions;
-- SELECT session_date, hall_id, COUNT(*) 
-- FROM (SELECT DATE(start_time) AS session_date, hall_id FROM sessions) t
-- GROUP BY session_date, hall_id
-- ORDER BY session_date, hall_id;
```
