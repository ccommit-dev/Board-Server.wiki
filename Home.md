<html>
<body>
<!--StartFragment--><h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: var(--base-text-weight-semibold, 600); line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid var(--borderColor-muted, var(--color-border-muted)); color: rgb(31, 35, 40); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong style="box-sizing: border-box; font-weight: var(--base-text-weight-semibold, 600);">코드 컨벤션</strong></h2>

ID | 기본규칙 | 추가규칙 | 예시
-- | -- | -- | --
클래스 | PascalCase |   | public class ProductDTO {}
인터페이스 | PascalCase | (Prefix)I | public interface ProductService {}
패키지명 | lowercase |   | package com.market.server.dto;
열거형 | PascalCase |   | public enum Status {}
메소드 | CamelCase |   | public void register()
프로퍼티 | CamelCase |   | private int accountId;
전역변수 | CamelCase |   | private String grade;
지역변수 | CamelCase |   | int idIndex;
파라메터 | CamelCase |   | public void login(String id)
상수 | UpperCase | SnakeCase | private static String LOGIN_ADMIN_ID;

<!--EndFragment-->
</body>
</html>


