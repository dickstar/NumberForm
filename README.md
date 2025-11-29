# Number to Chinese Converter (數字轉中文大寫)

這是一個 PHP 類別庫，用於將阿拉伯數字（整數）轉換為中文數字（大寫）。支援一般的轉換方式以及遞迴處理方式，適用於財務金額顯示或其他需要中文數字的場合。

## 功能介紹

*   **數字轉換**：將 0 到 1,000,000 之間的阿拉伯整數轉換為中文數字。
*   **兩種模式**：
    *   `chinese($number)`：一般轉換模式。
    *   `chinese_recursive($number)`：遞迴轉換模式。
*   **格式處理**：自動處理「零」、「一十」等中文語法細節（例如：100060 -> 十萬零六十）。

## 系統需求 (Requirements)

*   PHP 7.0 或以上版本
*   Composer (用於安裝依賴)

## 安裝與依賴 (Installation)

本專案使用 Composer 管理依賴。請確保您的環境中已安裝 Composer。

1.  複製專案到本地：
    ```bash
    git clone <repository_url>
    cd <repository_folder>
    ```

2.  安裝依賴 (包含 PHPUnit)：
    ```bash
    composer install
    ```

    這將會安裝 `phpunit/phpunit` 以及其他必要的套件，並建立 `vendor/` 目錄。

## 如何啟動與使用 (Usage)

由於這是一個類別庫，您可以透過以下方式在您的程式碼中使用它。

### 在程式中引用

請在您的 PHP 檔案中引入 `src/NumberFormClass.php` (若設定了 Composer Autoload 則可自動載入)。

範例程式碼：

```php
<?php
require 'vendor/autoload.php'; // 或是直接 require 'src/NumberFormClass.php';

$numberForm = new NumberForm();

try {
    // 一般轉換
    $result = $numberForm->chinese(12345);
    echo $result; // 輸出：一萬兩千三百四十五

    // 遞迴轉換
    $resultRecursive = $numberForm->chinese_recursive(100060);
    echo $resultRecursive; // 輸出：十萬零六十

} catch (Exception $e) {
    echo 'Error: ' . $e->getMessage();
}
?>
```

### 執行測試

本專案包含 PHPUnit 測試案例，位於 `tests/` 目錄下。您可以使用 Composer 安裝的 PHPUnit 來執行測試。

執行所有測試：

```bash
./vendor/bin/phpunit --bootstrap src/NumberFormClass.php tests/NumberFormClassTest.php
```

或是如果您已經設定好 `composer.json` 的 autoload，可以直接執行：

```bash
./vendor/bin/phpunit tests/NumberFormClassTest.php
```

## 資料庫結構 (Database)

本專案為純 PHP 邏輯運算類別庫，**不需使用任何資料庫**，因此無須設定資料庫連線或匯入 SQL 結構。
