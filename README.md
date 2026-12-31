<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PolyCode Studio · multi‑language program processor</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: #0b0f1a;
            font-family: 'Inter', system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif;
            color: #eef2ff;
            padding: 2rem 1.5rem;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .app-container {
            max-width: 1440px;
            width: 100%;
            background: rgba(18, 25, 40, 0.9);
            backdrop-filter: blur(10px);
            border-radius: 2.5rem;
            padding: 2rem 2rem 2rem 2rem;
            box-shadow: 0 25px 50px -8px rgba(0, 0, 0, 0.8), 0 0 0 1px rgba(100, 150, 255, 0.15);
            border: 1px solid rgba(70, 130, 255, 0.2);
        }

        .header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 2rem;
            flex-wrap: wrap;
            gap: 1rem;
        }

        .logo-area {
            display: flex;
            align-items: center;
            gap: 0.75rem;
            flex-wrap: wrap;
        }

        .logo-icon {
            font-size: 2.2rem;
            line-height: 1;
        }

        .logo-text-wrapper {
            display: flex;
            flex-direction: column;
            line-height: 1.1;
        }

        .logo-text {
            font-weight: 700;
            font-size: 1.8rem;
            letter-spacing: -0.02em;
            background: linear-gradient(135deg, #b7c9ff, #6d8cff);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }

        /* NEW: author name styling */
        .author-name {
            font-size: 0.78rem;
            font-weight: 500;
            color: #8da6f0;
            letter-spacing: 0.6px;
            margin-top: 2px;
            opacity: 0.9;
            padding-left: 2px;
        }

        .badge {
            background: #1e2b4a;
            padding: 0.4rem 1rem;
            border-radius: 30px;
            font-size: 0.8rem;
            font-weight: 500;
            color: #9bb5ff;
            border: 1px solid #2f4170;
            letter-spacing: 0.3px;
        }

        .grid-panel {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 2rem;
            margin-bottom: 2rem;
        }

        @media (max-width: 900px) {
            .grid-panel {
                grid-template-columns: 1fr;
                gap: 1.5rem;
            }
        }

        .card {
            background: #101826;
            border-radius: 1.8rem;
            padding: 1.6rem 1.6rem 1.8rem 1.6rem;
            border: 1px solid #25304b;
            box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.03), 0 15px 25px -12px #00000080;
            transition: border-color 0.15s;
        }

        .card:hover {
            border-color: #3b5290;
        }

        .card-header {
            display: flex;
            align-items: center;
            gap: 0.6rem;
            margin-bottom: 1.5rem;
            font-weight: 600;
            font-size: 1.2rem;
            color: #cbd9ff;
        }

        .card-header span {
            background: #1f2b44;
            padding: 0.3rem 0.7rem;
            border-radius: 12px;
            font-size: 0.75rem;
            color: #8da6f0;
            margin-left: auto;
        }

        .lang-selector {
            display: flex;
            flex-wrap: wrap;
            gap: 0.5rem;
            margin-bottom: 1.5rem;
            background: #0b111e;
            padding: 0.5rem;
            border-radius: 2rem;
            border: 1px solid #1e2c48;
        }

        .lang-btn {
            background: transparent;
            border: none;
            color: #9aa9d1;
            padding: 0.5rem 1rem;
            font-size: 0.8rem;
            font-weight: 500;
            border-radius: 1.5rem;
            cursor: pointer;
            transition: all 0.1s;
            flex: 1 0 auto;
            font-family: inherit;
            letter-spacing: 0.2px;
        }

        .lang-btn.active {
            background: #2d3f6e;
            color: #ffffff;
            box-shadow: 0 2px 8px rgba(45, 63, 110, 0.6);
            font-weight: 600;
        }

        .lang-btn:hover:not(.active) {
            background: #1a253c;
            color: #cddbff;
        }

        .code-area {
            background: #0a0f18;
            border-radius: 1.2rem;
            padding: 1rem 1rem 1rem 1.2rem;
            border: 1px solid #1e2c48;
            font-family: 'Fira Code', 'JetBrains Mono', 'Cascadia Code', monospace;
            font-size: 0.9rem;
            color: #d6e2ff;
            width: 100%;
            min-height: 250px;
            resize: vertical;
            outline: none;
            line-height: 1.6;
            transition: border 0.2s;
        }

        .code-area:focus {
            border-color: #5579e0;
            box-shadow: 0 0 0 2px rgba(85, 121, 224, 0.2);
        }

        .action-bar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-top: 1rem;
            gap: 0.8rem;
            flex-wrap: wrap;
        }

        .btn {
            background: #1e2b44;
            border: none;
            color: #e4ebff;
            font-weight: 500;
            padding: 0.7rem 1.5rem;
            border-radius: 2rem;
            cursor: pointer;
            font-size: 0.9rem;
            font-family: inherit;
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            transition: all 0.15s;
            border: 1px solid #304169;
            letter-spacing: 0.2px;
        }

        .btn-primary {
            background: #2f4790;
            border-color: #4e6cd6;
            color: white;
            box-shadow: 0 8px 18px -6px #1e3f9e;
        }

        .btn-primary:hover {
            background: #3c58b0;
            border-color: #6a87f0;
            transform: scale(1.01);
        }

        .btn:hover {
            background: #253556;
            border-color: #4e6cd6;
        }

        .output-area {
            background: #0a0f18;
            border-radius: 1.2rem;
            padding: 1.2rem 1.4rem;
            border: 1px solid #273759;
            font-family: 'Fira Code', 'JetBrains Mono', monospace;
            font-size: 0.9rem;
            line-height: 1.6;
            color: #c7d9ff;
            white-space: pre-wrap;
            word-break: break-word;
            max-height: 320px;
            overflow-y: auto;
            min-height: 140px;
            box-shadow: inset 0 0 20px #00000030;
        }

        .output-area::-webkit-scrollbar {
            width: 8px;
        }

        .output-area::-webkit-scrollbar-thumb {
            background: #2c3c60;
            border-radius: 10px;
        }

        .status-chip {
            background: #0c1320;
            border-radius: 30px;
            padding: 0.3rem 1rem;
            font-size: 0.75rem;
            color: #a3b8f0;
            border: 1px solid #273b5e;
            display: inline-flex;
            align-items: center;
            gap: 0.4rem;
        }

        .glow-dot {
            width: 8px;
            height: 8px;
            background: #4ade80;
            border-radius: 50%;
            display: inline-block;
            box-shadow: 0 0 10px #4ade80;
        }

        .footer-note {
            text-align: center;
            margin-top: 1.5rem;
            font-size: 0.7rem;
            color: #5a6d92;
            border-top: 1px solid #1e2a41;
            padding-top: 1.2rem;
            letter-spacing: 0.3px;
        }

        /* NEW: footer author highlight */
        .footer-author {
            color: #8da6f0;
            font-weight: 600;
            letter-spacing: 0.5px;
            margin-top: 0.4rem;
            font-size: 0.8rem;
        }

        .flex-row {
            display: flex;
            flex-wrap: wrap;
            gap: 0.8rem;
            align-items: center;
        }

        .icon-btn {
            background: transparent;
            border: 1px solid #2d3c5e;
            border-radius: 2rem;
            padding: 0.5rem 1rem;
            color: #afc0ec;
            font-size: 0.8rem;
            cursor: pointer;
            transition: all 0.1s;
            display: inline-flex;
            align-items: center;
            gap: 0.4rem;
        }

        .icon-btn:hover {
            background: #1b253e;
            border-color: #4760a0;
            color: #ffffff;
        }
    </style>
</head>
<body>
<div class="app-container">
    <!-- header -->
    <div class="header">
        <div class="logo-area">
            <div class="logo-icon">⚡</div>
            <div class="logo-text-wrapper">
                <div class="logo-text">PolyCode Studio</div>
                <!-- NEW: Author name under PolyCode Studio -->
                <div class="author-name">Muhammad Saad Joiya</div>
            </div>
            <div class="badge">multi‑language · process · generate</div>
        </div>
        <div class="status-chip">
            <span class="glow-dot"></span> engine ready
        </div>
    </div>

    <!-- main grid: source (left) & output (right) -->
    <div class="grid-panel">
        <!-- LEFT: input processor -->
        <div class="card">
            <div class="card-header">
                <span>📥</span> input · program processor
                <span>source</span>
            </div>

            <!-- language selector -->
            <div class="lang-selector" id="langSelector">
                <button class="lang-btn active" data-lang="python">Python</button>
                <button class="lang-btn" data-lang="javascript">JavaScript</button>
                <button class="lang-btn" data-lang="java">Java</button>
                <button class="lang-btn" data-lang="cpp">C++</button>
                <button class="lang-btn" data-lang="rust">Rust</button>
                <button class="lang-btn" data-lang="go">Go</button>
            </div>

            <!-- editable code area -->
            <textarea id="sourceCode" class="code-area" spellcheck="false" placeholder="Paste or type your program here..."># Example: Python program
def greet(name):
    return f"Hello, {name}!"

print(greet("PolyCode"))</textarea>

            <div class="action-bar">
                <div class="flex-row">
                    <button class="btn" id="loadExampleBtn">📋 load example</button>
                    <button class="btn" id="clearSourceBtn">🧹 clear</button>
                </div>
                <button class="btn btn-primary" id="processBtn">
                    ⚙️ process & generate
                </button>
            </div>
        </div>

        <!-- RIGHT: output generator -->
        <div class="card">
            <div class="card-header">
                <span>✨</span> generated · new program
                <span>output</span>
            </div>

            <!-- target language selector (only visual + used for generation) -->
            <div class="lang-selector" id="targetLangSelector">
                <button class="lang-btn" data-target="python">Python</button>
                <button class="lang-btn active" data-target="javascript">JavaScript</button>
                <button class="lang-btn" data-target="java">Java</button>
                <button class="lang-btn" data-target="cpp">C++</button>
                <button class="lang-btn" data-target="rust">Rust</button>
                <button class="lang-btn" data-target="go">Go</button>
            </div>

            <!-- output preview -->
            <div id="outputPreview" class="output-area">
                // generated code will appear here
            </div>

            <div class="action-bar" style="margin-top: 1.2rem;">
                <div class="flex-row">
                    <button class="icon-btn" id="copyOutputBtn">📎 copy output</button>
                    <button class="icon-btn" id="downloadOutputBtn">⬇ download</button>
                </div>
                <span class="status-chip" id="outputStatus">ready</span>
            </div>
        </div>
    </div>

    <!-- footer note with author -->
    <div class="footer-note">
        ⚡ PolyCode Studio — integrated multi-language processor · generates new programs in any target language
        <!-- NEW: Author name in footer -->
        <div class="footer-author">Developed by Muhammad Saad Joiya</div>
    </div>
</div>

<script>
    (function() {
        // ----- DOM elements -----
        const sourceTextarea = document.getElementById('sourceCode');
        const outputPreview = document.getElementById('outputPreview');
        const processBtn = document.getElementById('processBtn');
        const loadExampleBtn = document.getElementById('loadExampleBtn');
        const clearSourceBtn = document.getElementById('clearSourceBtn');
        const copyOutputBtn = document.getElementById('copyOutputBtn');
        const downloadOutputBtn = document.getElementById('downloadOutputBtn');
        const outputStatus = document.getElementById('outputStatus');

        // language buttons
        const sourceLangBtns = document.querySelectorAll('#langSelector .lang-btn');
        const targetLangBtns = document.querySelectorAll('#targetLangSelector .lang-btn');

        // state
        let currentSourceLang = 'python';      // default source language
        let currentTargetLang = 'javascript';  // default target language

        // ----- helper: update active button -----
        function setActiveButton(buttons, activeAttr, value) {
            buttons.forEach(btn => {
                if (btn.dataset[activeAttr] === value) {
                    btn.classList.add('active');
                } else {
                    btn.classList.remove('active');
                }
            });
        }

        // ----- source language change -----
        sourceLangBtns.forEach(btn => {
            btn.addEventListener('click', () => {
                const lang = btn.dataset.lang;
                if (lang) {
                    currentSourceLang = lang;
                    setActiveButton(sourceLangBtns, 'lang', lang);
                }
            });
        });

        // ----- target language change -----
        targetLangBtns.forEach(btn => {
            btn.addEventListener('click', () => {
                const target = btn.dataset.target;
                if (target) {
                    currentTargetLang = target;
                    setActiveButton(targetLangBtns, 'target', target);
                }
            });
        });

        // ----- example programs for each source language -----
        const examples = {
            python: `# Python example: greet & fibonacci
def fibonacci(n):
    a, b = 0, 1
    for _ in range(n):
        yield a
        a, b = b, a + b

def greet(name):
    return f"Hello, {name}!"

print(greet("PolyCode"))
print("Fibonacci:", list(fibonacci(8)))`,

            javascript: `// JavaScript example: map & reduce
const numbers = [1, 2, 3, 4, 5];
const doubled = numbers.map(n => n * 2);
const sum = numbers.reduce((acc, n) => acc + n, 0);

function greet(name) {
    return \`Hello, \${name}!\`;
}

console.log(greet("PolyCode"));
console.log("Doubled:", doubled, "Sum:", sum);`,

            java: `// Java example: class & method
public class Main {
    public static String greet(String name) {
        return "Hello, " + name + "!";
    }
    public static void main(String[] args) {
        System.out.println(greet("PolyCode"));
        int[] arr = {1,2,3,4,5};
        int sum = 0;
        for (int x : arr) sum += x;
        System.out.println("Sum: " + sum);
    }
}`,

            cpp: `// C++ example: vector & loop
#include <iostream>
#include <vector>
#include <string>

std::string greet(const std::string& name) {
    return "Hello, " + name + "!";
}

int main() {
    std::cout << greet("PolyCode") << std::endl;
    std::vector<int> nums = {1,2,3,4,5};
    int sum = 0;
    for (int n : nums) sum += n;
    std::cout << "Sum: " << sum << std::endl;
    return 0;
}`,

            rust: `// Rust example: greet & sum
fn greet(name: &str) -> String {
    format!("Hello, {}!", name)
}

fn main() {
    println!("{}", greet("PolyCode"));
    let nums = [1, 2, 3, 4, 5];
    let sum: i32 = nums.iter().sum();
    println!("Sum: {}", sum);
}`,

            go: `// Go example: greet & loop
package main

import "fmt"

func greet(name string) string {
    return "Hello, " + name + "!"
}

func main() {
    fmt.Println(greet("PolyCode"))
    nums := []int{1, 2, 3, 4, 5}
    sum := 0
    for _, n := range nums {
        sum += n
    }
    fmt.Println("Sum:", sum)
}`
        };

        // ----- load example according to current source language -----
        function loadExample() {
            const example = examples[currentSourceLang] || examples.python;
            sourceTextarea.value = example;
        }

        loadExampleBtn.addEventListener('click', loadExample);

        // ----- clear source -----
        clearSourceBtn.addEventListener('click', () => {
            sourceTextarea.value = '';
            sourceTextarea.focus();
        });

        // ----- core: generate a new program based on input & languages -----
        function generateProgram(sourceCode, sourceLang, targetLang) {
            if (!sourceCode || sourceCode.trim() === '') {
                return `// No source code provided.\n// Please write or paste a program in the left panel.`;
            }

            const hasGreet = /greet|hello/i.test(sourceCode);
            const hasFibonacci = /fibonacci|fib/i.test(sourceCode);
            const hasSum = /sum|reduce|total/i.test(sourceCode);
            const hasArray = /\[.*?\]|list|vector|array/i.test(sourceCode);

            const templates = {
                python: {
                    header: `# Generated Python program (processed from ${sourceLang})\n`,
                    greetFunc: `def greet(name):\n    return f"Hello, {name}!"\n\n`,
                    fibFunc: `def fibonacci(n):\n    a, b = 0, 1\n    result = []\n    for _ in range(n):\n        result.append(a)\n        a, b = b, a + b\n    return result\n\n`,
                    main: `def main():\n    print("✨ Generated by PolyCode Studio")\n`,
                    greetCall: `    print(greet("PolyCode"))\n`,
                    fibCall: `    print("Fibonacci:", fibonacci(8))\n`,
                    sumCall: `    print("Sum:", sum([1, 2, 3, 4, 5]))\n`,
                    footer: `\nif __name__ == "__main__":\n    main()\n`
                },
                javascript: {
                    header: `// Generated JavaScript program (processed from ${sourceLang})\n`,
                    greetFunc: `function greet(name) {\n    return \`Hello, \${name}!\`;\n}\n\n`,
                    fibFunc: `function fibonacci(n) {\n    let [a, b] = [0, 1];\n    const result = [];\n    for (let i = 0; i < n; i++) {\n        result.push(a);\n        [a, b] = [b, a + b];\n    }\n    return result;\n}\n\n`,
                    main: `function main() {\n    console.log("✨ Generated by PolyCode Studio");\n`,
                    greetCall: `    console.log(greet("PolyCode"));\n`,
                    fibCall: `    console.log("Fibonacci:", fibonacci(8));\n`,
                    sumCall: `    console.log("Sum:", [1, 2, 3, 4, 5].reduce((a, b) => a + b, 0));\n`,
                    footer: `}\n\nmain();\n`
                },
                java: {
                    header: `// Generated Java program (processed from ${sourceLang})\n`,
                    greetFunc: `    public static String greet(String name) {\n        return "Hello, " + name + "!";\n    }\n\n`,
                    fibFunc: `    public static int[] fibonacci(int n) {\n        int[] result = new int[n];\n        int a = 0, b = 1;\n        for (int i = 0; i < n; i++) {\n            result[i] = a;\n            int temp = a + b;\n            a = b;\n            b = temp;\n        }\n        return result;\n    }\n\n`,
                    main: `    public static void main(String[] args) {\n        System.out.println("✨ Generated by PolyCode Studio");\n`,
                    greetCall: `        System.out.println(greet("PolyCode"));\n`,
                    fibCall: `        int[] fib = fibonacci(8);\n        System.out.print("Fibonacci: ");\n        for (int x : fib) System.out.print(x + " ");\n        System.out.println();\n`,
                    sumCall: `        int[] nums = {1, 2, 3, 4, 5};\n        int sum = 0;\n        for (int x : nums) sum += x;\n        System.out.println("Sum: " + sum);\n`,
                    footer: `    }\n}\n`
                },
                cpp: {
                    header: `// Generated C++ program (processed from ${sourceLang})\n`,
                    greetFunc: `#include <iostream>\n#include <string>\n#include <vector>\n\nstd::string greet(const std::string& name) {\n    return "Hello, " + name + "!";\n}\n\n`,
                    fibFunc: `std::vector<int> fibonacci(int n) {\n    std::vector<int> result;\n    int a = 0, b = 1;\n    for (int i = 0; i < n; i++) {\n        result.push_back(a);\n        int temp = a + b;\n        a = b;\n        b = temp;\n    }\n    return result;\n}\n\n`,
                    main: `int main() {\n    std::cout << "✨ Generated by PolyCode Studio" << std::endl;\n`,
                    greetCall: `    std::cout << greet("PolyCode") << std::endl;\n`,
                    fibCall: `    auto fib = fibonacci(8);\n    std::cout << "Fibonacci: ";\n    for (int x : fib) std::cout << x << " ";\n    std::cout << std::endl;\n`,
                    sumCall: `    std::vector<int> nums = {1, 2, 3, 4, 5};\n    int sum = 0;\n    for (int x : nums) sum += x;\n    std::cout << "Sum: " << sum << std::endl;\n`,
                    footer: `    return 0;\n}\n`
                },
                rust: {
                    header: `// Generated Rust program (processed from ${sourceLang})\n`,
                    greetFunc: `fn greet(name: &str) -> String {\n    format!("Hello, {}!", name)\n}\n\n`,
                    fibFunc: `fn fibonacci(n: usize) -> Vec<i32> {\n    let mut result = Vec::new();\n    let mut a = 0;\n    let mut b = 1;\n    for _ in 0..n {\n        result.push(a);\n        let temp = a + b;\n        a = b;\n        b = temp;\n    }\n    result\n}\n\n`,
                    main: `fn main() {\n    println!("✨ Generated by PolyCode Studio");\n`,
                    greetCall: `    println!("{}", greet("PolyCode"));\n`,
                    fibCall: `    println!("Fibonacci: {:?}", fibonacci(8));\n`,
                    sumCall: `    let nums = [1, 2, 3, 4, 5];\n    let sum: i32 = nums.iter().sum();\n    println!("Sum: {}", sum);\n`,
                    footer: `}\n`
                },
                go: {
                    header: `// Generated Go program (processed from ${sourceLang})\n`,
                    greetFunc: `package main\n\nimport "fmt"\n\nfunc greet(name string) string {\n    return "Hello, " + name + "!"\n}\n\n`,
                    fibFunc: `func fibonacci(n int) []int {\n    result := make([]int, n)\n    a, b := 0, 1\n    for i := 0; i < n; i++ {\n        result[i] = a\n        a, b = b, a+b\n    }\n    return result\n}\n\n`,
                    main: `func main() {\n    fmt.Println("✨ Generated by PolyCode Studio")\n`,
                    greetCall: `    fmt.Println(greet("PolyCode"))\n`,
                    fibCall: `    fmt.Println("Fibonacci:", fibonacci(8))\n`,
                    sumCall: `    nums := []int{1, 2, 3, 4, 5}\n    sum := 0\n    for _, x := range nums {\n        sum += x\n    }\n    fmt.Println("Sum:", sum)\n`,
                    footer: `}\n`
                }
            };

            const tpl = templates[targetLang];
            if (!tpl) {
                return `// unsupported target language: ${targetLang}`;
            }

            let generated = tpl.header;
            generated += `// processed from ${sourceLang} · target: ${targetLang}\n`;
            generated += `// (automatically generated by PolyCode Studio)\n\n`;

            if (hasGreet || !hasFibonacci) {
                generated += tpl.greetFunc;
            }
            if (hasFibonacci) {
                generated += tpl.fibFunc;
            }

            generated += tpl.main;

            if (hasGreet || !hasFibonacci) {
                generated += tpl.greetCall;
            }
            if (hasFibonacci) {
                generated += tpl.fibCall;
            }
            if (hasSum || hasArray) {
                generated += tpl.sumCall;
            } else {
                if (!hasGreet && !hasFibonacci) {
                    generated += tpl.sumCall;
                }
            }

            generated += tpl.footer;

            generated += `\n// --- processed from ${sourceLang} source ---\n`;
            generated += `// Original code contained: ${hasGreet ? 'greet/hello ' : ''}${hasFibonacci ? 'fibonacci ' : ''}${hasSum ? 'sum/reduce ' : ''}${hasArray ? 'array/list ' : ''}`.trim();
            if (generated.endsWith('//')) generated = generated.slice(0, -2) + '// no strong pattern detected, but generated a standard program.';

            return generated;
        }

        // ----- process button -----
        processBtn.addEventListener('click', () => {
            const sourceCode = sourceTextarea.value;
            if (!sourceCode.trim()) {
                outputPreview.textContent = '⚠️ Please enter some source code first.';
                outputStatus.textContent = 'empty source';
                return;
            }

            const generated = generateProgram(sourceCode, currentSourceLang, currentTargetLang);
            outputPreview.textContent = generated;
            outputStatus.textContent = 'generated ✓';

            if (window.innerWidth < 900) {
                outputPreview.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
            }
        });

        // ----- copy output -----
        copyOutputBtn.addEventListener('click', async () => {
            const text = outputPreview.textContent;
            if (!text || text === '// generated code will appear here') {
                outputStatus.textContent = 'nothing to copy';
                return;
            }
            try {
                await navigator.clipboard.writeText(text);
                outputStatus.textContent = 'copied ✓';
                setTimeout(() => outputStatus.textContent = 'ready', 1500);
            } catch (err) {
                outputStatus.textContent = 'copy failed';
                setTimeout(() => outputStatus.textContent = 'ready', 1500);
            }
        });

        // ----- download output as file -----
        downloadOutputBtn.addEventListener('click', () => {
            const text = outputPreview.textContent;
            if (!text || text === '// generated code will appear here') {
                outputStatus.textContent = 'nothing to download';
                return;
            }
            const extMap = {
                python: 'py',
                javascript: 'js',
                java: 'java',
                cpp: 'cpp',
                rust: 'rs',
                go: 'go'
            };
            const ext = extMap[currentTargetLang] || 'txt';
            const blob = new Blob([text], { type: 'text/plain' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `generated_${currentTargetLang}.${ext}`;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
            outputStatus.textContent = 'downloaded ✓';
            setTimeout(() => outputStatus.textContent = 'ready', 1500);
        });

        // ----- initial setup -----
        loadExample();
        outputPreview.textContent = '// generated code will appear here\n// click "process & generate"';
        setActiveButton(sourceLangBtns, 'lang', 'python');
        setActiveButton(targetLangBtns, 'target', 'javascript');

        sourceTextarea.addEventListener('input', () => {
            outputStatus.textContent = 'source modified';
        });
    })();
</script>
</body>
</html>
