# Text parsing today in Perl

Most programs use text parsing and they do it in a bad way:

> use String::Util 'trim';

> open FH, "<$fname" or die "Can't open file $fname";
> while(<FH>) {
>   chomp;
>   $_ = trim $_;
>   my (@fields) = split /\s+/;
>   # do something
> }
> close FH;

This is ugly. Also the part where it says C<# do something> can be laboriously complex with several if/else blocks. And if the file enables line-wrapping, this is very difficult to write.

# Text::Parser based code today



# Proposal for Text::Parser

## Simplest parser

You can define a simple parser in just a few lines in your C<::main> program

> use Text::Parser;

> my $parser = Text::Parser->new(auto_chomp => 1, auto_split => 1, auto_trim => 'b');
> $parser->extract_records('uc() eq "EMAIL:" and defined()' => \&get_email);
> $parser->read($fname);

## Complex parser class

For complex text formats with multiple rules:

> package NewParser;
> use Moose;
> extends 'Text::Parser';
> use Text::Parser::RecordExtractor;
>   
> extraction_rule 'COLLECT_EMAIL', 'uc() eq "EMAIL:" and defined()' => \&get_email;
>   
> sub BUILDARGS {
>   return {
>     auto_chomp => 1,
>     auto_split => 1,
>     auto_trim  => 'b',
>     extractor  => __PACKAGE__,
>   };
> }

In the main program:

> use NewParser;

> my $parser = NewParser->new();
> $parser->read($fname);