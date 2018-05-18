# 欢迎
走过路过，给颗小星星~ 小白快速找题用 ctrl+f 查找
# 关于我
略略略
Given a year, return the century it is in. The first century spans from the year 1 up to and including the year 100, the second - from the year 101 up to and including the year 200, etc.

Example

For year = 1905, the output should be
centuryFromYear(year) = 20;
For year = 1700, the output should be
centuryFromYear(year) = 17.

`function centuryFromYear(year) {
  let str = String(year);
  
  if (str.length < 3) {
    return 1;
  }
  
  let arrStr = str.split('');
  
  // remove the last 2 elements
  let lastElements = arrStr.splice(arrStr.length-2);
  
  
  let valueForIncreaseCentury = +(+lastElements[1] > 0);
  
  return parseInt(arrStr.join('')) + valueForIncreaseCentury;
}
`