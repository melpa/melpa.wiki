# How do I get my package to byte-compile cleanly?

The GNU Emacs Lisp Reference Manual contains a [comprehensive section on byte-compilation](https://www.gnu.org/software/emacs/manual/html_node/elisp/Byte-Compilation.html#Byte-Compilation).  When we review packages for MELPA, we target the latest stable version of Emacs.

A common mistake is to compile code in an instance of Emacs that
has already loaded some of that code and/or its dependencies.  Enabling e.g. the `flycheck` extension can help you
root these out, or you can restart Emacs using `emacs -Q` and try compiling with
an unmodified runtime.  Alternatively, an external tool might help you out:

- [makem.sh](https://github.com/alphapapa/makem.sh): designed with to make testing and linting as simple as possible
- [melpazoid](https://github.com/riscy/melpazoid): often used in MELPA review; testing and linting inside a container

# Why should I use the same prefix for everything in my package?

A simple and fair way to prevent namespace collisions across MELPA (and
hopefully elsewhere) is to ask that the package, variable names, and function
names all use the same prefix.  In very rare cases we do make exceptions to
this rule (e.g. backward compatibility with a package predating this rule) --
and `package-lint` has some of these exceptions built into it.

If you find your variable names are getting *unmanageably* long, look into using
[shorthands](https://www.gnu.org/software/emacs/manual/html_node/elisp/Shorthands.html)
or [visual shorthands](https://github.com/gggion/visual-shorthands.el).


# How do I make package-lint check a package with multiple files?

See the documentation for `package-lint-main-file`.  One way to make use of this
variable is to add the following somewhere in each of your secondary files (just
make sure that it isn't inside your `;;; Commentary` block):

```elisp
;; Local variables:
;; package-lint-main-file: "my-main-file.el"
;; end:
```


# When/why should I write a mode?

In most cases, simply _loading_ a package should not cause any side effects such
as configuring advice or performing network I/O.  (There are a few known
exceptions, such as adding entries to `auto-mode-alist` or
`auth-source-backend-parser-functions`.)  It's better to wait for the user to
explicitly ask for these things to happen by providing entrypoints through
[major and minor
modes](https://www.gnu.org/software/emacs/manual/html_node/elisp/Modes.html).


# Should I really fix  _all_ the errors and warnings?

It's true that some of the checkers will raise warnings over benign issues.  But
when opening a request to add a package to MELPA, please try to fix as many as
you can.  We'll try our best to be helpful.

Here are some of the benefits: you won't get used to seeing them, which could
cause you to disregard real issues in the future.  By the same reasoning, it's
better if the users who are installing your package only see byte-compilation
warnings when something is wrong on their side.  The checkers also serve as a
crude but effective means of quality control for MELPA reviewers, and
negotiating "grey areas" tends to take more time (ours and yours) than simply
fixing them.


# How do I make a package containing multiple themes?

Choosing filenames in multi-theme packages can be tricky: typically you should
have a "main" file that shares the same name as your package, and each theme
file should begin with your package prefix while also ending in `-theme.el`.

As a rough guideline to help with this, below is an example of a multi-theme
package called `purple-themes`.  First comes our main file, `purple-themes.el`:
```elisp
;;; purple-themes.el --- Purple themes

;;; Code:
(defgroup purple-themes nil "Purple themes" :prefix "purple-themes-" :group 'faces)
(defvar purple-themes-main-color "#FF00FF")

;;; ###autoload
(add-to-list
 ;; Register themes when this file is loaded or when the buffer is evaluated:
 'custom-theme-load-path
 (if load-file-name (file-name-directory load-file-name) default-directory))

(provide 'purple-themes)
;;; purple-themes.el ends here
```

From here we can define the actual color themes, for example a dark variant.
This file should begin with `purple-themes-` and end with `-theme.el`:
```elisp
;;; purple-themes-dark-theme.el --- Purple themes: dark variant

;;; Code:
(require 'purple-themes)

(deftheme purple-themes-dark "Purple themes: dark variant.")
(custom-theme-set-faces
 'purple-themes-dark
 `(default ((t (:background "midnight blue" :foreground ,purple-themes-main-color)))))

(provide-theme 'purple-themes-dark)
(provide 'purple-themes-dark-theme)
;;; purple-themes-dark-theme.el ends here

;; Local variables:
;; package-lint-main-file: "purple-themes.el"
;; end:
```
