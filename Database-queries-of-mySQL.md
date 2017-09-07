두개의 테이블을 사용합니다.
1. 웹이나 카카오톡을 통해서 내린 명령을 쌓아놓는 테이블
- 순차적으로 하나씩 라즈베리파이가 읽어가면서 처리합니다.
- 하나가 완료되면 그다음것을 읽어갑니다.
2. 현재 화분의 설정상태를 저장하는 테이블
- 불시의 프로그램종료, 전원차단 등의 상태를 대비하여 

````
-- phpMyAdmin SQL Dump
-- version 2.11.5.1
-- http://www.phpmyadmin.net
--

SET SQL_MODE="NO_AUTO_VALUE_ON_ZERO";

--
-- 데이터베이스: `jaeyong1`
--

-- --------------------------------------------------------

--
-- 테이블 구조 `tb_remote`
--

DROP TABLE IF EXISTS `tb_remote`;
CREATE TABLE IF NOT EXISTS `tb_remote` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `tm` datetime DEFAULT NULL,
  `command` varchar(50) DEFAULT NULL,
  `state` varchar(15) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=MyISAM  DEFAULT CHARSET=utf8 COMMENT='remote table for garden' AUTO_INCREMENT=85 ;

--
-- 테이블의 덤프 데이터 `tb_remote`
--

INSERT INTO `tb_remote` (`id`, `tm`, `command`, `state`) VALUES
(1, '2017-07-17 22:51:28', 'fan 10 min', 'ok'),
(2, '2017-07-17 23:01:35', 'lamp on', 'ok'),

-- --------------------------------------------------------

--
-- 테이블 구조 `tb_remote_garden_now`
--

DROP TABLE IF EXISTS `tb_remote_garden_now`;
CREATE TABLE IF NOT EXISTS `tb_remote_garden_now` (
  `tm` datetime DEFAULT NULL,
  `lamp` int(11) DEFAULT NULL,
  `fan` int(11) DEFAULT NULL,
  `humidity` int(11) DEFAULT NULL,
  `temperature` int(11) DEFAULT NULL,
  `reserved1` varchar(10) DEFAULT NULL,
  `reserved2` varchar(10) DEFAULT NULL,
  `reserved3` varchar(10) DEFAULT NULL
) ENGINE=MyISAM DEFAULT CHARSET=utf8;

--
-- 테이블의 덤프 데이터 `tb_remote_garden_now`
--

INSERT INTO `tb_remote_garden_now` (`tm`, `lamp`, `fan`, `humidity`, `temperature`, `reserved1`, `reserved2`, `reserved3`) VALUES
('2017-09-07 13:21:46', 0, 0, 59, 27, 'a', 'b', 'c');

````