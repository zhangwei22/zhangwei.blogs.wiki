### 请求传过来的String是text格式，响应的String也是text格式
### 直接上java代码
### 说明：对大部分mysql表转换有效，纯手写，可能有一些bug。如有发现，欢迎交流
```
package com.rules.web.controller;

import com.alibaba.druid.util.StringUtils;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestMethod;
import org.springframework.web.bind.annotation.ResponseBody;

import java.sql.Types;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

/**
 * Created by zhangwei on 17/8/17.
 */
@RequestMapping("sqlToJavaBean")
@Controller
public class SqlToJavaBeanController {
    private static final Logger logger = LoggerFactory.getLogger(SqlToJavaBeanController.class);

    private static Pattern linePattern = Pattern.compile("_(\\w)");

    @RequestMapping(value = "exchangeJavaBean", method = RequestMethod.POST)
    @ResponseBody
    public Object exchangeJavaBean(String textArea) {
        logger.info("into exchangeJavaBean");
        Map<String, Object> resultMap = new HashMap<>();
        String beanText = "";
        logger.info("textArea:{}", textArea);
        List<String> strList = textToStringArr(textArea);
        logger.info("start convert field.");
        for (String str : strList) {
            String realStr = convertField(str);
            System.out.println(realStr);
            beanText += realStr + "\n";
        }
        resultMap.put("beanText", beanText);
        return resultMap;
    }

    /**
     * 剔除冗余行
     */
    private List<String> textToStringArr(String sqlText) {
        List<String> strList = new ArrayList<>();
        String[] strArr = sqlText.split("\n");
        for (String str : strArr) {
            if (StringUtils.isEmpty(str)) {
                continue;
            }
            if ("例：".equals(str)) {
                continue;
            }
            if (str.contains("CREATE TABLE") || str.contains("create table")) {
                continue;
            }
            if (str.contains("PRIMARY KEY") || str.contains("PRIMARY KEY") || str.contains("ENGINE") || str.contains("engine") || str.contains("UNIQUE KEY") || str.contains("unique key")) {
                break;
            }
            if ((str.contains("KEY") && str.contains("USING")) || (str.contains("key") && str.contains("using"))) {
                continue;
            }
            strList.add(str);
        }
        logger.info("line number:{}", strList.size());
        return strList;
    }

    /**
     * 解析字段行
     */
    private String convertField(String lineStr) {
        String realLine = "private ";
        lineStr = lineStr.trim();
        String[] lines = lineStr.split(" ");
        String index1 = lines[0];
        index1 = index1.trim();
        String index2 = lines[1];
        index2 = index2.trim();
        String indexMax = lines[lines.length - 1];
        indexMax = indexMax.trim();
        if (index1.contains("`")) {
            index1 = index1.replace("`", "");
        }
        if (index1.contains("_")) {
            index1 = index1.toLowerCase();
            Matcher matcher = linePattern.matcher(index1);
            StringBuffer sb = new StringBuffer();
            while (matcher.find()) {
                matcher.appendReplacement(sb, matcher.group(1).toUpperCase());
            }
            matcher.appendTail(sb);
            index1 = sb.toString();
        }
        if (index2.contains("(")) {
            String ss[] = index2.split("\\(");
            index2 = ss[0];
        }
        if (index2.endsWith(",")) {
            index2 = index2.replace(",", "");
        }
        index2 = getObjectType(index2);
        //System.out.println("index2:" + index2);
        index2 = index2.concat(" ");
        realLine = realLine.concat(index2);
        realLine = realLine.concat(index1);
        realLine = realLine.concat(";   ");
        if (!indexMax.endsWith("',") && !indexMax.endsWith("'")) {
            indexMax = "";
        } else {
            if (indexMax.endsWith(",")) {
                indexMax = indexMax.substring(0, indexMax.length() - 1);
            }
            indexMax = indexMax.replace("'", "");
            indexMax = "//".concat(indexMax);
        }
        realLine = realLine.concat(indexMax);
        return realLine;
    }

    /**
     * 类型转换
     */
    public String getObjectType(String type) {
        switch (type) {
            case "varchar":
                return "String";
            case "char":
                return "String";
            case "blob":
                return "byte[]";
            case "text":
                return "String";
            case "int":
                return "Integer";
            case "tinyint":
                return "Integer";
            case "smallint":
                return "Integer";
            case "mediumint":
                return "Integer";
            case "bit":
                return "Integer";
            case "bigint":
                return "Long";
            case "float":
                return "Float";
            case "double":
                return "Double";
            case "decimal":
                return "BigDecimal";
            case "boolean":
                return "Integer";
            case "datetime":
                return "Timestamp";
            case "timestamp":
                return "Timestamp";
            case "year":
                return "Date";
            default:
                return null;
        }
    }
}

```