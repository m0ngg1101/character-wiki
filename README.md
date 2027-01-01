<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>캐릭터 위키 아카이브</title>
  <style>
    :root {
      --bg-color: #f4f5f7;
      --paper-bg: #ffffff;
      --text-color: #212529;
      --text-muted: #5f6368;
      --border-color: #dcdcdc;
      --accent-color: #008275; /* 나무위키 느낌의 청록색 포인트 */
      --accent-light: #e6f3f1;
      --infobox-bg: #fafafa;
      --danger-color: #d9534f;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", "Malgun Gothic", sans-serif;
      background-color: var(--bg-color);
      color: var(--text-color);
      line-height: 1.6;
      font-size: 15px;
    }

    /* 상단 네비게이션 바 */
    header {
      background-color: var(--accent-color);
      color: white;
      padding: 12px 16px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      position: sticky;
      top: 0;
      z-index: 100;
      box-shadow: 0 2px 4px rgba(0,0,0,0.1);
    }

    header h1 {
      font-size: 1.1rem;
      font-weight: 700;
    }

    .header-actions {
      display: flex;
      gap: 8px;
    }

    button {
      cursor: pointer;
      border: none;
      border-radius: 4px;
      padding: 6px 12px;
      font-size: 0.85rem;
      font-weight: 600;
      transition: opacity 0.2s;
    }

    button:active {
      opacity: 0.7;
    }

    .btn-light {
      background-color: rgba(255,255,255,0.2);
      color: white;
    }

    .btn-primary {
      background-color: var(--accent-color);
      color: white;
    }

    .btn-danger {
      background-color: var(--danger-color);
      color: white;
    }

    .btn-outline {
      background-color: transparent;
      border: 1px solid var(--border-color);
      color: var(--text-color);
    }

    /* 메인 레이아웃 */
    .app-container {
      display: flex;
      max-width: 1200px;
      margin: 0 auto;
      min-height: calc(100vh - 50px);
    }

    /* 사이드바 (다중 캐릭터 목록) */
    .sidebar {
      width: 240px;
      background-color: var(--paper-bg);
      border-right: 1px solid var(--border-color);
      padding: 16px;
      flex-shrink: 0;
    }

    .sidebar-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 12px;
      padding-bottom: 8px;
      border-bottom: 2px solid var(--accent-color);
    }

    .sidebar-header h2 {
      font-size: 0.95rem;
    }

    .char-list {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .char-item {
      padding: 8px 10px;
      border-radius: 4px;
      cursor: pointer;
      display: flex;
      justify-content: space-between;
      align-items: center;
      border: 1px solid transparent;
    }

    .char-item:hover {
      background-color: var(--bg-color);
    }

    .char-item.active {
      background-color: var(--accent-light);
      border-color: var(--accent-color);
      color: var(--accent-color);
      font-weight: 700;
    }

    .char-item-name {
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
      flex: 1;
    }

    /* 위키 문서 영역 */
    .wiki-content {
      flex: 1;
      background-color: var(--paper-bg);
      padding: 24px;
      margin: 16px;
      border: 1px solid var(--border-color);
      border-radius: 4px;
      box-shadow: 0 1px 3px rgba(0,0,0,0.05);
    }

    .doc-header {
      border-bottom: 2px solid var(--border-color);
      padding-bottom: 10px;
      margin-bottom: 20px;
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      flex-wrap: wrap;
      gap: 10px;
    }

    .doc-title {
      font-size: 1.8rem;
      font-weight: 700;
    }

    .doc-subtitle {
      font-size: 0.85rem;
      color: var(--text-muted);
    }

    /* 위키 레이아웃 (모바일은 1단, PC는 인포박스 우측 배치) */
    .wiki-body {
      display: flex;
      flex-direction: column;
      gap: 24px;
    }

    /* 인포박스 (기본 정보 표) */
    .infobox {
      width: 100%;
      max-width: 340px;
      margin: 0 auto;
      border: 2px solid var(--accent-color);
      background-color: var(--infobox-bg);
      border-radius: 4px;
      overflow: hidden;
    }

    .infobox-title {
      background-color: var(--accent-color);
      color: white;
      text-align: center;
      padding: 8px;
      font-weight: 700;
      font-size: 1.1rem;
    }

    .infobox-image-area {
      background-color: #fff;
      text-align: center;
      padding: 12px;
      border-bottom: 1px solid var(--border-color);
    }

    .infobox-image-area img {
      max-width: 100%;
      max-height: 300px;
      object-fit: cover;
      border-radius: 4px;
      display: block;
      margin: 0 auto;
    }

    .no-image {
      height: 180px;
      background-color: #eee;
      color: #888;
      display: flex;
      align-items: center;
      justify-content: center;
      border-radius: 4px;
      font-size: 0.9rem;
    }

    .image-upload-btn {
      display: inline-block;
      margin-top: 8px;
      font-size: 0.8rem;
      padding: 4px 10px;
      background-color: var(--bg-color);
      border: 1px solid var(--border-color);
      border-radius: 4px;
      cursor: pointer;
    }

    .infobox table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.9rem;
    }

    .infobox th, .infobox td {
      border-top: 1px solid var(--border-color);
      padding: 8px 10px;
      text-align: left;
      vertical-align: top;
    }

    .infobox th {
      width: 32%;
      background-color: var(--accent-light);
      color: #111;
      font-weight: 600;
      border-right: 1px solid var(--border-color);
    }

    .infobox td input {
      width: 100%;
      border: 1px solid transparent;
      background: transparent;
      font-family: inherit;
      font-size: 0.9rem;
      padding: 2px 4px;
      border-radius: 3px;
    }

    .infobox td input:focus {
      outline: none;
      border-color: var(--accent-color);
      background-color: #fff;
    }

    /* 목차 */
    .toc {
      background-color: var(--infobox-bg);
      border: 1px solid var(--border-color);
      padding: 12px 16px;
      display: inline-block;
      min-width: 200px;
      margin-bottom: 16px;
      border-radius: 4px;
    }

    .toc-title {
      font-weight: 700;
      margin-bottom: 6px;
      font-size: 0.95rem;
    }

    .toc ul {
      list-style: none;
      padding-left: 8px;
      font-size: 0.9rem;
    }

    .toc a {
      color: var(--accent-color);
      text-decoration: none;
    }

    .toc a:hover {
      text-decoration: underline;
    }

    /* 서사 문단 섹션 */
    .wiki-sections {
      flex: 1;
    }

    .wiki-section {
      margin-bottom: 24px;
    }

    .wiki-section h3 {
      font-size: 1.25rem;
      border-bottom: 1px solid var(--border-color);
      padding-bottom: 4px;
      margin-bottom:
