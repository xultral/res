// ==UserScript==
// @name         密码框显隐按钮
// @namespace    local.password-visibility
// @version      1.1.0
// @description  在密码框上方或两侧显示显隐按钮，避开下方的密码管理器弹窗
// @match        https://*/*
// @match        http://*/*
// @run-at       document-idle
// @grant        none
// ==/UserScript==

(() => {
    'use strict';

    const host = document.createElement('tm-password-visibility');
    const shadow = host.attachShadow({ mode: 'closed' });

    const style = document.createElement('style');
    style.textContent = `
        :host {
            all: initial;
            position: fixed;
            z-index: 2147483647;
        }
        button {
            appearance: none;
            font: 13px/1.4 system-ui, sans-serif;
            color: CanvasText;
            background: Canvas;
            border: 1px solid GrayText;
            border-radius: 6px;
            padding: 5px 9px;
            white-space: nowrap;
            cursor: pointer;
            box-shadow: 0 2px 6px rgb(0 0 0 / 15%);
        }
    `;

    const button = document.createElement('button');
    button.type = 'button';
    button.tabIndex = -1; // 不改变网页的 Tab 顺序，键盘可用快捷键。
    button.title = '快捷键：Alt + Shift + P';

    shadow.append(style, button);
    host.style.display = 'none';
    document.documentElement.append(host);

    let field = null;
    let revealed = false;
    let frame = 0;

    function hasNearbyToggle(input) {
        const rect = input.getBoundingClientRect();
        const selector = [
            'button', '[role="button"]', 'input[type="button"]',
            '[aria-label]', '[title]', '[data-action]',
            '[class*="password" i]', '[class*="eye" i]'
        ].join(',');

        const hint = /(?:show|hide|toggle|reveal|view|visible|visibility)[\s_-]*(?:the[\s_-]*)?(?:password|pwd)|(?:password|pwd)[\s_-]*(?:show|hide|toggle|reveal|view|visible|visibility|eye)|(?:显示|查看|隐藏|切换|明文)\s*密[码碼]|(?:顯示|檢視|隱藏|切換)\s*密[码碼]|(?:^|[\s_-])(?:eye-off|eye-slash|icon-eye|fa-eye)(?:$|[\s_-])/i;

        const seen = new Set();
        let scope = input.parentElement || input.getRootNode();

        for (let depth = 0; scope && depth < 3; depth++, scope = scope.parentElement) {
            if (scope === document.body || scope === document.documentElement) break;

            for (const control of scope.querySelectorAll(selector)) {
                if (seen.has(control)) continue;
                seen.add(control);

                if (control === input || control.contains(input)) continue;

                const r = control.getBoundingClientRect();
                if (!r.width || !r.height ||
                    getComputedStyle(control).visibility !== 'visible') continue;

                const nearby = r.right >= rect.left - 36 &&
                    r.left <= rect.right + 36 &&
                    r.bottom > rect.top &&
                    r.top <= rect.bottom + 12;

                if (!nearby) continue;

                const label = [
                    control.getAttribute('aria-label'),
                    control.getAttribute('title'),
                    control.getAttribute('data-action'),
                    control.getAttribute('class'),
                    control.textContent
                ].join(' ');

                if (hint.test(label)) return true;
            }

            if (scope.tagName === 'FORM') break;
        }

        return false;
    }

    function mask() {
        if (revealed && field?.type === 'text') field.type = 'password';
        revealed = false;
    }

    function close() {
        mask();
        field = null;
        host.style.display = 'none';
    }

    function draw() {
        if (!field?.isConnected) return close();

        if (field.type === 'password') {
            revealed = false;
        } else if (!revealed || field.type !== 'text') {
            return close();
        }

        const r = field.getBoundingClientRect();
        const width = document.documentElement.clientWidth;
        const height = document.documentElement.clientHeight;

        if (!r.width || !r.height || r.bottom <= 0 || r.top >= height ||
            r.right <= 0 || r.left >= width) {
            host.style.display = 'none';
            return;
        }

        button.textContent = revealed ? '隐藏密码' : '显示密码';
        host.style.display = 'block';

        const b = button.getBoundingClientRect();
        const gap = 8;
        const margin = 4;

        const alignedLeft = Math.max(
            margin,
            Math.min(r.right - b.width, width - b.width - margin)
        );
        const sideTop = Math.max(
            margin,
            Math.min(r.top + (r.height - b.height) / 2, height - b.height - margin)
        );

        // 优先上方，其次右侧、左侧，给下方的自动填充弹窗留出空间。
        const positions = [
            { left: alignedLeft, top: r.top - b.height - gap },
            { left: r.right + gap, top: sideTop },
            { left: r.left - b.width - gap, top: sideTop }
        ];

        const position = positions.find(({ left, top }) =>
            left >= margin &&
            top >= margin &&
            left + b.width <= width - margin &&
            top + b.height <= height - margin
        );

        if (!position) {
            host.style.display = 'none';
            return;
        }

        host.style.left = `${position.left}px`;
        host.style.top = `${position.top}px`;
    }

    function scheduleDraw() {
        if (!field || frame) return;

        frame = requestAnimationFrame(() => {
            frame = 0;
            if (field) draw();
        });
    }

    function toggle() {
        if (!field?.isConnected) return close();

        if (field.type === 'password') {
            field.type = 'text';
            revealed = field.type === 'text';
        } else if (revealed) {
            mask();
        }

        draw();
    }

    function setTarget(target) {
        if (target === host || target === field) return;

        close();
        if (!(target instanceof HTMLInputElement) ||
            target.type !== 'password' || target.disabled ||
            hasNearbyToggle(target)) return;

        field = target;
        draw();
    }

    function focusedElement() {
        let element = document.activeElement;
        while (element?.shadowRoot?.activeElement) {
            element = element.shadowRoot.activeElement;
        }
        return element;
    }

    // 点击按钮时保留密码框焦点。
    button.addEventListener('pointerdown', event => event.preventDefault());
    button.addEventListener('click', toggle);

    // 事件委托也适用于页面后来插入的密码框。
    document.addEventListener('focusin', event => {
        setTarget(event.composedPath()[0]);
    }, true);

    document.addEventListener('focusout', () => {
        setTimeout(() => {
            if (!field) return;
            const active = focusedElement();
            if (active !== field && active !== host) close();
        }, 0);
    }, true);

    document.addEventListener('keydown', event => {
        if (!field || focusedElement() !== field) return;

        if (event.key === 'Escape' && revealed) {
            mask();
            draw();
        } else if (!event.repeat && event.altKey && event.shiftKey &&
                   !event.ctrlKey && !event.metaKey && event.code === 'KeyP') {
            event.preventDefault();
            toggle();
        }
    }, true);

    document.addEventListener('submit', event => {
        if (field?.form === event.target) {
            mask();
            draw();
        }
    }, true);

    window.addEventListener('blur', close);
    window.addEventListener('focus', () => setTarget(focusedElement()));

    document.addEventListener('visibilitychange', () => {
        if (document.hidden) close();
    });

    window.addEventListener('scroll', scheduleDraw, { capture: true, passive: true });
    window.addEventListener('resize', scheduleDraw);

    new MutationObserver(scheduleDraw).observe(document.documentElement, {
        childList: true,
        subtree: true
    });

    setTarget(focusedElement());
})();
