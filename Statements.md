Following types of statements are supported by JSX.  The differences from JavaScript are:

* block statements cannot have labels
* the introduction of _super_(...) statement
* _delete_ is a statement instead of an expression
* argument of _catch_ statement can be typed, and thus the statement is nestable

|Statement|Description|
|---------|-----------|
|;|empty statement|
|{ _statement_* }|block statement|
|_expr_;|evaluates the _expr_|
|return;|returns void|
|return _expr_;|returns the result of the _expr_|
|if (_expr_) _statement_ [else _statement_]|if statement|
|delete _expr_;|deletes the property of a Map returned by the _expr_|
|break;|exits from the inner-most loop or switch statement|
|break _LABEL_;|exits to the loop or switch statement with label _LABEL_|
|continue;|skips to the end of the loop statement|
|continue _LABEL_;|skip to the end of the loop statement with label _LABEL_|
|[_LABEL_:]do _statement_ while (_expr_);|do-while statement|
|[_LABEL_:]for (_expr_ in _expr_) _statement_|for-in statement|
|[_LABEL_:]for (var _varname_ in _expr_) _statement_||
|[_LABEL_:]for (_expr_; _expr_; _expr_) _statement_|for statement|
|[_LABEL_:]for (var _varname_ = _expr_; _expr_; _expr_) _statement_||
|[_LABEL_:]while (_expr_) _statement_|while statement|
|[_LABEL_:]switch (_expr_) _statement_|switch statement|
|case _expr_:_statement_|case statement|
|default:_statement_|default statement|
|super(...);|calls the constructor of the super class|
|try { _statement_* } [catch (_varname_ : _type_) { _statement_* }]* [finally { _statement_* }]|try-catch-finally statement|
