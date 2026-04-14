English (.engl) is a programming language where the source code is an essay.
You write sections and paragraphs describing what you want your app to do, and
the compiler turns that into working code.

The central design principle of .engl is:

  The programmer should never be thinking about syntax while writing.
  They should be thinking about their app.

.engl has no required syntax beyond section headings. Everything else — types,
annotations, parameter names, return values, data shapes — is inferred by the
LLM from the prose you write.

Build model:
  submit      — Full build via the Ralph Loop (transpile + compile, with
                error feedback between rounds). Produces a runnable artifact.
  grade paper — Execute the already-built artifact.