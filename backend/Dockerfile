FROM php:8.2-fpm

# Workdir
WORKDIR /var/www

# System deps (lean) + libraries for GD, ZIP, SQLite
RUN apt-get update \
 && apt-get install -y --no-install-recommends \
    git \
    unzip \
    libpng-dev \
    libjpeg62-turbo-dev \
    libfreetype6-dev \
    libonig-dev \
    libxml2-dev \
    libzip-dev \
    sqlite3 \
    && rm -rf /var/lib/apt/lists/*

# PHP extensions (include both MySQL and SQLite)
RUN docker-php-ext-configure gd --with-freetype --with-jpeg \
 && docker-php-ext-install -j$(nproc) \
    pdo_mysql \
    pdo_sqlite \
    mbstring \
    exif \
    pcntl \
    bcmath \
    gd \
    zip

# Install Composer
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

# Copy app files
COPY . .
RUN mkdir -p database && touch database/database.sqlite


# Composer install happens INSIDE the image (not on the host)
RUN composer install \
      --no-dev \
      --prefer-dist \
      --no-interaction \
      --no-ansi \
      --no-progress \
  && php -r "file_exists('.env') || copy('.env.example', '.env');" \
  && php artisan key:generate --force \
  && chown -R www-data:www-data storage bootstrap/cache \
  && find storage bootstrap/cache -type d -exec chmod 775 {} +

# Expose Laravel dev server port
EXPOSE 8000

# Start Laravel HTTP server (simple). For prod, switch to FPM + Nginx.
CMD ["php", "artisan", "serve", "--host=0.0.0.0", "--port=8000"]